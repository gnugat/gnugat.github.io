---
layout: post
title: "Blazingly PHPast Symfony 8.2"
description: "Upgrading from Symfony 8.1 to 8.2, with no other changes, handles 12% more requests per second: profiling where the gains come from, in Classic and Worker Modes."
image: /images/blazingly-phpast-users-per-phase-82.png
toc: true
tags:
    - symfony
    - frankenphp
    - blazingly-phpast
---

In [Blazingly PHPast Symfony 8.1](/2026/11/06/blazingly-phpast-symfony-81.html),
we submited an idiomatic Symfony app to a challenge where we try to handle as many users as possible,
on a "cheap" $12 server (1 VCPU, 2 GB RAM, SQLite database).

Our app uses Symfony 8.1, Doctrine DBAL (the ORM wasn't necessary, and slowed us down),
and FrankenPHP (with both worker mode, and classic mode which is equivalent to PHP-FPM).

We've profiled the app so thoroughly that the OPcodes started doing curtseys just in case we were peeking.

Turns out ~50% of the CPU is spent in:

* Linux (27%: network, system calls)
* Go (15%: Caddy's HTTP server, Go's runtime)
* SQLite (12%: our SQL queries)

The remaining ~50% is PHP which In Classic Mode,
apart from the fact that we rebuild the Kernel for each request,
is mostly taken by the framwework:

* 13.5% in creating the DBAL Connection service
    * 7.1% being DoctrineBundle registering the DBAL types
* 9.9% in [booting the kernel](#booting-the-kernel)
* 6.9% in [resolving `%env()%`](#resolving-env-vars)
* 1.3% in [creating the EventDispatcher](#compiled-eventdispatcher)

Same story in Worker Mode, but in slightly different parts:

* 12.4% in the [worker loop](#garbage-collection-in-the-runner)
  (`gc_collect_cycles()` after every request and FrankenPHP setting up superglobals)
* 10.9% in [routing](#matched-route-log), security and listeners
  (e.g. the [ErrorHandler's loggers](#error-handler-loggers), the [controller attributes](#controller-attributes))
* 6.0% in [Request](#request-bags) / Response
* 5.5% in controller and argument resolving
* 2.4% in service resets

I've upgraded the app to Symfony 8.2 with no extra change / optimisations,
re-submitted it and it got scored with 500 more handled users (from 18.5k to 19k)!

In this article we'll walk through the different improvements,
and at the end we'll look at what's left to optimise.

> **TL;DR**:<br>
> <br>
> Upgrading from Symfony 8.1.11 to 8.2.0, with no other changes:<br>
> <br>
> - _Classic_: 166 to 187 req/s (+12.7%)<br>
> - _Worker_: 618 to 693 req/s (+12.1%)<br>
> <br>
> <img alt="Line chart of users handled per phase, throttled to a quarter of a CPU core: Worker Mode climbs from 1,000 users (p0) to 5,250 (p12), then 5,750 with Symfony 8.2; Classic Mode from 250 to 1,500, then 1,750" src="/images/blazingly-phpast-users-per-phase-82.png" width="100%" />

* [Classic Mode](#classic-mode):
    * [Booting the Kernel](#booting-the-kernel): No more `SodiumVault` when there are no secrets
    * [FrameworkBundle Split](#frameworkbundle-split): One bundle per component, instantiated on demand
    * [Resolving ENVVARs](#resolving-env-vars): Runtime mode resolved lazily
    * [Compiled EventDispatcher](#compiled-eventdispatcher): Listeners as an array, not closures
* [Worker Mode](#worker-mode):
    * [Garbage Collection in the Runner](#garbage-collection-in-the-runner): Only when the root buffer is half full
    * [Matched Route Log](#matched-route-log): No more `Request::getUri()` for a discarded message
    * [ErrorHandler Loggers](#error-handler-loggers): Filtered once per worker, not per request
    * [Controller Attributes](#controller-attributes): Cached instead of read with Reflection
    * [Request Bags](#request-bags): Set without Reflection
* [Results](#results): +12% in both modes
* [What About the Serializer?](#serializer): A third faster
* [Conclusion](#conclusion): What's left to optimise

## Classic Mode {#classic-mode}

In Classic Mode the kernel is rebuilt for every request,
so most of 8.2's gains there come from creating and booting it faster.

### Booting the Kernel {#booting-the-kernel}

> Nobody expects the... _check notes..._ `SodiumVault`?

To measure it on our app, I've profiled Classic Mode with Excimer,
with the same setup as the [previous article's profiles](/2026/11/06/blazingly-phpast-symfony-81.html#conclusion)
(throttled to a quarter of a core, 750 users),
and booting the kernel got almost twice as fast:

| Classic Mode, PHP CPU per request                      |      Symfony 8.1.11 |      Symfony 8.2.0 |
|--------------------------------------------------------|--------------------:|-------------------:|
| `Kernel::preBoot()` reading the trusted hosts, proxies |        3.6% (47 µs) |       1.2% (14 µs) |
| `initializeBundles()`                                  |        0.9% (11 µs) |       0.9% (10 µs) |
| `initializeContainer()`                                |        0.8% (11 µs) |       1.1% (12 µs) |
| `FrameworkBundle::boot()`                              |        2.8% (37 µs) |       2.3% (27 µs) |
| `getHttpKernel()` (incl. the EventDispatcher)          |        2.5% (33 µs) |       0.9% (11 µs) |
| the rest                                               |        0.7% (~9 µs) |       0.4% (~5 µs) |
| **Total**                                              |  **11.3% (147 µs)** |   **6.7% (79 µs)** |

> _Note_: The µs are inflated by the profiler and the throttling,
> so compare them with each other, not with the request times of the Results section.

Leaving the [EventDispatcher](#compiled-eventdispatcher) aside, we can see that `Kernel::preBoot()` gains the most,
and this comes from the following section:

```php
        // %env(default::SYMFONY_TRUSTED_HOSTS)%
        if ($container->hasParameter('kernel.trusted_hosts') && $trustedHosts = $container->getParameter('kernel.trusted_hosts')) {
            Request::setTrustedHosts(/* ... */);
        }

        // %env(default::SYMFONY_TRUSTED_PROXIES)%
        if ($container->hasParameter('kernel.trusted_proxies') && $container->hasParameter('kernel.trusted_headers') && $trustedProxies = $container->getParameter('kernel.trusted_proxies')) {
            // ...
        }
```

In 8.1 when we try to read the first ENVVAR that isn't set,
we look for it in the EnvVarLoaders,
which ends up instantiating some dependencies including `SodiumVault` for the Secrets Vault
(even for apps that have no `config/secrets` directory, like ours):

```php
// Symfony 8.1, compiled container
return $container->privates['container.env_var_processor'] = new EnvVarProcessor($container, new RewindableGenerator(function () use ($container) {
    yield 0 => ($container->privates['secrets.env_var_loader'] ?? $container->load('getSecrets_EnvVarLoaderService'));
}, 1));
```

Symfony 8.2 only registers the vault's loader when its directory exists:

```php
// Symfony 8.2, compiled container
return $container->privates['container.env_var_processor'] = new EnvVarProcessor($container, new RewindableGenerator(fn () => new \EmptyIterator(), 0));
```

> _Note_: Stuck on Symfony 8.1 and not using secrets? Disable the vault:
>
> ```yaml
> framework:
>     secrets:
>         enabled: false
> ```

Symfony 8.2 also no longer throws (and catches) an `EnvNotFoundException` for missing env vars with a default:
it now checks whether the env var is defined first.

> _Note_: Read more about it here:<br>
> - [PR #66324 [FrameworkBundle] Register the secrets env var loader only when a vault directory exists](https://github.com/symfony/symfony/pull/66324)<br>
> - [PR #67176 [DependencyInjection] Resolve undefined env vars that have a default without throwing an exception](https://github.com/symfony/symfony/pull/67176)

To tell the two apart, here's the `%env()%` part of booting:

| Classic Mode, PHP CPU per request               | Symfony 8.1.11 | Symfony 8.2.0 |
|-------------------------------------------------|---------------:|--------------:|
| `preBoot()`: creating the secrets vault         |   1.5% (19 µs) |            0% |
| `preBoot()`: reading the env vars               |   2.1% (27 µs) |  1.2% (14 µs) |
| `FrameworkBundle::boot()`: reading the env vars |   0.9% (11 µs) |   0.6% (8 µs) |

> _Note_: The vault is only created once per kernel, on the first missing env var,
> so only `kernel.trusted_hosts` pays for it.
> The other reads only save the exception.

### FrameworkBundle Split {#frameworkbundle-split}

> What has FrameworkBundle ever done for us?

In the past I've been arguing in favour of a [leaner FrameworkBundle](/2015/12/23/symfony-micro-framework.html),
but "less dependencies = more performance" hasn't been true since PHP 7.4 and Symfony 4.4,
when Class Preloading was introduced.

Yet in 8.2 the FrameworkBundle has moved many Component configuration and services into their own bundles:

* `ConsoleBundle` (this one since 8.1)
* `ServicesBundle` (also 8.1!)
* `RouterBundle`
* `SerializerBundle`
* ...

These get registered automatically, there's nothing to change in `config/bundles.php`:
FrameworkBundle declares them with the new `#[RequiredBundle]` attribute,
and skips the ones whose component isn't installed:

```php
#[RequiredBundle(ServicesBundle::class)]
#[RequiredBundle(RouterBundle::class)]
#[RequiredBundle(CacheBundle::class)]
#[RequiredBundle(ConsoleBundle::class, ignoreOnInvalid: true)]
#[RequiredBundle(SerializerBundle::class, ignoreOnInvalid: true)]
// ... 33 in total
class FrameworkBundle extends Bundle
```

The point is to have each component ship its own wiring:
previously a new feature meant a patch in both the component and FrameworkBundle,
and `FrameworkExtension` had grown to 4,007 lines (plus 3,207 for its `Configuration`)!

This makes the life of maintainers (and contributors) easier,
but does it help make the app faster? Let's check:

|                                 | Symfony 8.1.11 |       Symfony 8.2.0 |
|---------------------------------|---------------:|--------------------:|
| Bundles registered              |              5 |                  11 |
| Container factory files         |            158 |                 178 |
| Preloaded classes               |            161 |                 178 |
| Files included per request      |            304 |                 302 |
| Classes declared per request    |            200 |                 199 |
| Services created per request    |             38 |                  37 |

In the case of our application, we still use the components whose configuration moved out,
so we get the same services, and the container even got a bit bigger.

The split makes things leaner for apps that can do without FrameworkBundle
(e.g. a console app with only `ConsoleBundle`), which isn't our case.

In 8.1, while the kernel cached the list of bundles it still instantiated all of them,
which could have meant that doubling the number of bundles (from 5 to 11) would make the booting slower:

```php
// Symfony 8.1, var/cache/prod/App_KernelProdContainer.bundles.php
return [
    'ServicesBundle' => new \Symfony\Component\DependencyInjection\Kernel\ServicesBundle(),
    'ConsoleBundle' => new \Symfony\Component\Console\ConsoleBundle(),
    'FrameworkBundle' => new \Symfony\Bundle\FrameworkBundle\FrameworkBundle(),
    'DoctrineBundle' => new \Doctrine\Bundle\DoctrineBundle\DoctrineBundle(),
    'SecurityBundle' => new \Symfony\Bundle\SecurityBundle\SecurityBundle(),
];
```

In 8.2 it only instantiates the ones that have something to do at boot
(FrameworkBundle and DoctrineBundle here), the others are only listed by class name:

```php
// Symfony 8.2, var/cache/prod/App_KernelProdContainer.bundles.php
return [[
    // These don't use boot(), shutdown(), etc...
    // But they do help build the container on cache warmup
    'ServicesBundle' => 'Symfony\\Component\\DependencyInjection\\Kernel\\ServicesBundle',
    'ConsoleBundle' => 'Symfony\\Component\\Console\\ConsoleBundle',
    'RouterBundle' => 'Symfony\\Component\\Routing\\RouterBundle',
    // ...
], [
    'FrameworkBundle' => new \Symfony\Bundle\FrameworkBundle\FrameworkBundle(),
    'DoctrineBundle' => new \Doctrine\Bundle\DoctrineBundle\DoctrineBundle(),
]];
```

And this ends up giving us a small potato boost of 1 µs
(profiled the same way as in the [Booting the Kernel section](#booting-the-kernel)):

| Classic Mode, PHP CPU per request | Symfony 8.1.11 |       Symfony 8.2.0 |
|-----------------------------------|---------------:|--------------------:|
| Bundles instantiated per boot     |              5 |                   2 |
| `initializeBundles()`             |   0.9% (11 µs) |        0.9% (10 µs) |

> _Note_: Read more about it here:<br>
> - [New in Symfony 8.1: HTTP-Less Symfony Applications](https://symfony.com/blog/new-in-symfony-8-1-http-less-symfony-applications)<br>
> - [New in Symfony 8.2: One Bundle per Component](https://symfony.com/blog/new-in-symfony-8-2-one-bundle-per-component)<br>
> - [PR #63880 [DependencyInjection] Add #[RequiredBundle], ServicesBundle and ConsoleBundle](https://github.com/symfony/symfony/pull/63880) (8.1)<br>
> - [PR #65948 [FrameworkBundle] Move every configuration section to a bundle shipped by its own component](https://github.com/symfony/symfony/pull/65948) (8.2)<br>
> - [PR #65925 [DependencyInjection][HttpKernel] Instantiate on demand the bundles that have nothing to do at boot time](https://github.com/symfony/symfony/pull/65925) (8.2)

### Resolving ENVVARs {#resolving-env-vars}

> And now for something completely deferred.

In 8.1 the following ENVVAR gets resolved on every request in Classic Mode:

```php
new DebugHandlersListener(null, $container->getEnv('bool:default::key:web:default:kernel.runtime_mode:'));
```

> _Note_: `DebugHandlersListener` is the ErrorHandler that's required for all environments,
> including prod (it's not a dev tool despite what its name may suggest). 

Surprisingly this single call takes 2.5% of PHP time (32 µs, profiled the same way as in the [Booting the Kernel section](#booting-the-kernel)),
mainly because it chains quite a few EnvVarProcessors:

* `bool:`: input (the rest of the string) is cast as boolean (ENVVARs are string)
* `default::`: fallback to `null`
* `key`: input is an array and we grab the value for the `web` key from it
* `default:kernel.runtime_mode:`: fallback to container parameter `kernel.runtime_mode`

Think that's the end of it? Non, non, non, since no ENVVAR name is provided,
we always use the parameter `kernel.runtime_mode` which is defined in `KernelTrait` as `%env(query_string:default:container.runtime_mode:APP_RUNTIME_MODE)%`:

* `query_string`: input is a URL query parameter (e.g. `web=1&worker=1`),
  and is transformed as an array (e.g. `['web' => '1', 'worker' => '1']`)
* `default:container.runtime_mode:`: fallback to container parameter `container.runtime_mode`
* `APP_RUNTIME_MODE`: the ENVVAR that's set by `symfony/runtime`

But this is only necessary in **console events**!

In 8.2 this was wrapped in a closure to make it lazy loaded,
so it's no longer called on each request:

```
new DebugHandlersListener(null, fn () => $container->getEnv('bool:default::key:web:default:kernel.runtime_mode:'));
```

> _Note_: Read more about it here:<br>
> - [New in Symfony 8.2: Performance Improvements](https://symfony.com/blog/new-in-symfony-8-2-performance-improvements)<br>
> - [PR #66367 [FrameworkBundle][HttpKernel] Skip resolving the runtime mode on web requests](https://github.com/symfony/symfony/pull/66367)

### Compiled EventDispatcher {#compiled-eventdispatcher}

> Listen very carefully, I shall compile this only once.

In Symfony 8.1 the container calls `addListener()` on the dispatcher for ALL event listeners,
which is a disadvantage in Classic Mode, because each request doesn't necessarily dispatch ALL the events:

```php
$instance = new EventDispatcher();
$instance->addListener('kernel.request', [fn () => ($container->privates['debug.debug_handlers_listener'] ??= new DebugHandlersListener(null, $container->getEnv('bool:default::key:web:default:kernel.runtime_mode:'))), 'configure'], 2048);
$instance->addListener('kernel.request', [fn () => ($container->privates['validate_request_listener'] ??= new ValidateRequestListener()), 'onKernelRequest'], 256);
$instance->addListener('kernel.request', [fn () => ($container->privates['doctrine.dbal.idle_connection_listener'] ?? self::getDoctrine_Dbal_IdleConnectionListenerService($container)), 'onKernelRequest'], 192);
$instance->addListener('kernel.request', [fn () => ($container->privates['locale_listener'] ?? self::getLocaleListenerService($container)), 'setDefaultLocale'], 100);
$instance->addListener('kernel.request', [fn () => ($container->privates['router_listener'] ?? self::getRouterListenerService($container)), 'onKernelRequest'], 32);
$instance->addListener('kernel.request', [fn () => ($container->privates['locale_listener'] ?? self::getLocaleListenerService($container)), 'onKernelRequest'], 16);
$instance->addListener('kernel.request', [fn () => ($container->privates['security.firewall'] ?? self::getSecurity_FirewallService($container)), 'configureLogoutUrlGenerator'], 8);
$instance->addListener('kernel.request', [fn () => ($container->privates['security.firewall'] ?? self::getSecurity_FirewallService($container)), 'onKernelRequest'], 8);
// ... 36 listeners in our app, plus 6 for the firewall's dispatcher
```

In Symfony 8,.2 the container now will create an array of events mapped to their listeners:

```php
$container->services['event_dispatcher'] = new CompiledEventDispatcher([
    'kernel.request' => [
        2048 => [['debug.debug_handlers_listener', 'configure']],
        256 => [['validate_request_listener', 'onKernelRequest']],
        192 => [['doctrine.dbal.idle_connection_listener', 'onKernelRequest']],
        100 => [['locale_listener', 'setDefaultLocale']],
        32 => [['router_listener', 'onKernelRequest']],
        16 => [['locale_listener', 'onKernelRequest']],
        8 => [['security.firewall', 'configureLogoutUrlGenerator'], ['security.firewall', 'onKernelRequest']],
    ],
    // ...
], new ServiceLocator(/* ... */));
```

Since the array is not using dynamic things like closures (as it was in 8.1),
it can be kept in shared memory with OPCache.

They are still instantiated lazily, but this time using the ServiceLocator.

> _Note_: Read more about it here:<br>
> - [New in Symfony 8.2: Compiled Event Dispatcher](https://symfony.com/blog/new-in-symfony-8-2-compiled-event-dispatcher)<br>
> - [PR #66122 [EventDispatcher] Add CompiledEventDispatcher](https://github.com/symfony/symfony/pull/66122)

Profiled the same way as in the [Booting the Kernel section](#booting-the-kernel):

| Classic Mode, PHP CPU per request | Symfony 8.1.11 | Symfony 8.2.0 |
|-----------------------------------|---------------:|--------------:|
| Creating the EventDispatcher      |   1.5% (19 µs) |   0.1% (2 µs) |
| **All of PHP**                    |   **1,298 µs** |  **1,187 µs** |

In Worker Mode the dispatcher is created once per worker, so it makes no difference there.

> _Note_: `addListener()`, `addSubscriber()`, `removeListener()` and `removeSubscriber()`
> are deprecated on the `CompiledEventDispatcher`:
> listeners should be declared in the container,
> or added to the new `ScopedEventDispatcher` that wraps it.<br>
> <br>
> Autowiring `Symfony\Component\EventDispatcher\EventDispatcherInterface` is deprecated too,
> use `Symfony\Contracts\EventDispatcher\EventDispatcherInterface` if you only dispatch events.

## Worker Mode {#worker-mode}

In Worker Mode the kernel and the dispatcher are only created once per worker,
so the gains come from what runs on every request: the worker loop, the listeners and the Request.

### Garbage Collection in the Runner {#garbage-collection-in-the-runner}

> [Garbage CollectooooooooOOOOOOOOOoooooooor (fix metal=true)](https://www.youtube.com/watch?v=A8b7HFUXPqk&pp=ygUUbmFub3dhciBoZWxsbyB3b3JsZCA%3D)

Finally a section that benefits Worker Mode!

To understand it we need to know a bit more about how PHP manages memory,
more specifically how each value is assigned a "refcount" that tells PHP how many places are pointing at it:

```php
$blackadderPlan = new Cunning(); // refcount = 1
$baldrickPlan = $blackadderPlan; // refcount = 2
$baldrickPlan->backup = $baldrickPlan; // refcount = 3, a cycle
unset($blackadderPlan); // refcount = 2
$baldrickPlan = null; // refcount = 1, unreachable so cannot be freed (without the GC)
```

Once the refcount gets to 0 PHP can free memory without having to wait for the garbage collector,
but if it goes down without reaching 0, PHP can't tell whether the value is still in use,
or only kept alive by a reference cycle (e.g. an object pointing to itself).

So PHP stores these values in a "root buffer", and once it holds 10,001 of them (the threshold), the GC runs automatically.
If that run frees fewer than 100 cycles, PHP raises the threshold by 10,000 (up to 1,000,000,000),
so apps that create few cycles end up triggering it less and less often.

In 8.1 `FrankenPhpWorkerRunner::run()` manually calls `gc_collect_cycles()` after every request,
so that PHP doesn't trigger it in the middle of one.

But we've seen in the [previous article](/2026/11/06/blazingly-phpast-symfony-81.html#memory-leaks)
that our app frees `0` cycles, so all these collections are wasted work.

In 8.2 it only collects when the root buffer is at least half full:

```php
        $loops = 0;
        do {
            $ret = frankenphp_handle_request($handler);

            // ...

            // Symfony 8.1
            // gc_collect_cycles();
            
            // Symfony 8.2:
            if (($gc = gc_status())['roots'] >= $gc['threshold'] / 2) {
                gc_collect_cycles();
            }
        } while ($ret && (0 >= $this->loopMax || ++$loops < $this->loopMax));
```

To measure it, I've profiled Worker Mode the same way as in the [Booting the Kernel section](#booting-the-kernel).

`gc_collect_cycles()` is called by `FrankenPhpWorkerRunner::run()` itself, outside of the request handler,
so that function's own time is the GC plus FrankenPHP's C code that hands each request over to PHP:

| Worker Mode, PHP CPU per request           | Symfony 8.1.11 |       Symfony 8.2.0 |
|--------------------------------------------|---------------:|--------------------:|
| `FrankenPhpWorkerRunner::run()` itself     |          72 µs |               11 µs |
| The request handler (unchanged)            |          73 µs |               76 µs |
| **All of PHP**                             |     **668 µs** |          **558 µs** |

In our app the root buffer never goes above 69 roots,
so skipping the collections saves 61 µs per request,
about 9% of PHP's time in Worker Mode.


> _Note_: Read more about it here:<br>
> - [PR #67006 [Runtime] Collect garbage cycles in `FrankenPhpWorkerRunner` only when needed](https://github.com/symfony/symfony/pull/67006)<br>
> - [PR #66883 [HttpKernel] Release the services of the container when the kernel shuts down](https://github.com/symfony/symfony/pull/66883)<br>
> - [PR #67179 [FrameworkBundle][HttpKernel] Collect garbage cycles in the callers of `Kernel::shutdown()`](https://github.com/symfony/symfony/pull/67179)<br>
> - [PR #67005 [DependencyInjection] Reset the container when the kernel shuts down](https://github.com/symfony/symfony/pull/67005)<br>
> - [PR #67253 [DependencyInjection][EventDispatcher][Serializer] Break the reference cycles of the event dispatcher and the serializers when the kernel shuts down](https://github.com/symfony/symfony/pull/67253)<br>
> - [PR #67160 [DependencyInjection][HttpKernel] Collect garbage cycles in `KernelTestCase` and `KernelBrowser` only when needed](https://github.com/symfony/symfony/pull/67160)

### Matched Route Log {#matched-route-log}

> **Blackadder**: Baldrick, where's the log message?<br>
> **Baldrick**: I put it in the fire, sir.

In 8.1, before matching the route, `RouterListener` fills the `RequestContext` with the parts of the request's URI
(scheme, host, port, base URL, path, query string),
and once the route is matched it logs it as follows:

```php
// Symfony 8.1, RouterListener::onKernelRequest()
$this->logger?->info('Matched route "{route}".', [
    'route' => $parameters['_route'] ?? 'n/a',
    'route_parameters' => $parameters,
    'request_uri' => $request->getUri(),
    'method' => $request->getMethod(),
]);
```

If we look at `request_uri` more closely,
we'll see that `getUri()` works out all of these parts again, from the `Request`.

It's fixed in 8.2, by reusing the `RequestContext`:

```php
// Symfony 8.2
$this->logger?->info('Matched route "{route}".', [
    'route' => $parameters['_route'] ?? 'n/a',
    'route_parameters' => $parameters,
    'request_uri' => $this->getRequestUri($request),
    'method' => $request->getMethod(),
]);
```

| Worker Mode, PHP CPU per request          | Symfony 8.1.11 | Symfony 8.2.0 |
|-------------------------------------------|---------------:|--------------:|
| Building the URI of the matched route log |   0.9% (6 µs)  |   0.2% (1 µs) |

> _Note_: Read more about it here:<br>
> - [PR #67181 [HttpKernel] Build the URI logged for the matched route from the request context](https://github.com/symfony/symfony/pull/67181)

### ErrorHandler Loggers {#error-handler-loggers}

> It's really hard to find a new blockquote for each section!

Symfony's ErrorHandler will log errors, and can also be configured to turn the error into an exception,
but if that exception isn't caught then the kernel will render an error page and re-log the error.

That's a problem, we don't want to log the same error twice, so to avoid that
`DebugHandlersListener` removes the ErrorHandler's loggers for errors that get turned into exception :smart: .

But Kernel Event Listeners like `DebugHandlersListener` are run on EVERY requests,
and in 8.1 with worker mode it run unecessarily that ErrorHandler removal block:

```php
// Symfony 8.1, DebugHandlersListener::configure()
if ($handler instanceof ErrorHandler) {
    $handler->setExceptionHandler($this->exceptionHandler);
    if (null !== $hasRun) {
        $throwAt = $handler->throwAt(0) | \E_ERROR | \E_CORE_ERROR | \E_COMPILE_ERROR | \E_USER_ERROR | \E_RECOVERABLE_ERROR | \E_PARSE;
        $loggers = [];

        foreach ($handler->setLoggers([]) as $type => $log) {
            if ($type & $throwAt) {
                $loggers[$type] = [null, $log[1]];
            }
        }

        $handler->setLoggers($loggers);
    }
}
```

In 8.2, the listener remembers which ErrorHandler it has already handled, and skips removing the loggers when it's the same one:

```php
// Symfony 8.2
if (null !== $hasRun && $handler !== $this->configuredErrorHandler?->get()) {
    $this->configuredErrorHandler = \WeakReference::create($handler);
    // ... same as before
}
```

Seems like a small optimisation, but surprisingly it has some impact:

| Worker Mode, PHP CPU per request | Symfony 8.1.11 | Symfony 8.2.0 |
|----------------------------------|---------------:|--------------:|
| `DebugHandlersListener`          |  2.3% (16 µs)  |   1.0% (5 µs) |

> _Note_: Read more about it here:<br>
> - [PR #67156 [HttpKernel] Filter the loggers of the error handler once instead of on every main request](https://github.com/symfony/symfony/pull/67156)

### Controller Attributes {#controller-attributes}

> Reflection, on every request, re-instantiating attributes over and over again? It's an omnishambles.

`ControllerAttributesListener` listens to `kernel.controller` (so called on every requests),
and dispatches a dedicated event for each of the controller's attributes (`#[IsGranted]`, `#[Cache]`, etc),
so that their listeners can act on them.

But to do so, it needs to read them first.

In 8.1 this was done using Reflection, by instantiating all attributes:

```php
// Symfony 8.1, ControllerEvent::getAttributes()
$class = match (true) {
    \is_array($this->controller) && method_exists(...$this->controller) => new \ReflectionClass($this->controller[0]),
    // ...
};
$attributes = [];

foreach (array_merge($class?->getAttributes() ?? [], $this->controllerReflector->getAttributes()) as $attribute) {
    if (class_exists($attribute->getName())) {
        $attributes[] = $attribute->newInstance();
    }
}
```

In 8.2 during the first request the listener caches the attributes in a static array,
and clones them for the following requests (listeners are allowed to change them):

```php
// Symfony 8.2, ControllerAttributesListener::getAttributes()
$attributes = [];
foreach (self::$attributesCache[$key] ??= $event->getAttributes('*') as $attribute) {
    $attributes[] = clone $attribute;
}
```

| `ControllerAttributesListener`, PHP CPU per request | Symfony 8.1.11 | Symfony 8.2.0 |
|-----------------------------------------------------|---------------:|--------------:|
| Worker Mode                                         |   3.3% (22 µs) |  2.4% (13 µs) |
| Classic Mode                                        |   2.8% (36 µs) |  4.1% (48 µs) |

We can note that in Classic Mode building that cache (about 5 µs) is a waste (we rebuild it on every requests).

Don't panic! The other 7 µs or so aren't a slowdown of existing code:
they're the cost of a new 8.2 feature, [`#[RecoverableAttribute]`](https://symfony.com/blog/new-in-symfony-8-2-recovering-from-controller-attribute-failures), which the listener now supports.

> _Note_: Read more about it here:<br>
> - [PR #67186 [HttpKernel] Cache the attributes and argument metadata of controllers](https://github.com/symfony/symfony/pull/67186)<br>
> - [PR #67218 [HttpKernel] Share the cached metadata of controllers between instances](https://github.com/symfony/symfony/pull/67218)

### Request Bags {#request-bags}

> Reflection: mostly harmless.

Since 8.1, writing directly to the bags of a `Request` (`$request->query = ...`) triggers a deprecation,
through a property hook:

```php
// Symfony 8.1
public InputBag $query {
    set {
        trigger_deprecation('symfony/http-foundation', '8.1', 'Directly setting property "query" of "%s" is deprecated; pass query parameters as a constructor argument or call "initialize()" instead.', static::class);

        $this->query = $value;
    }
}
// ... same for the 6 other bags
```

But `Request::initialize()` needs to set the bags without triggering its own deprecation,
so it went through Reflection, as `setRawValue()` writes a property without calling its hook:

```php
// Symfony 8.1
public function initialize(array $query = [], /* ... */): void
{
    self::setProperty($this, 'request', new InputBag($request));
    self::setProperty($this, 'query', new InputBag($query));
    // ... 5 more bags
}

private static function setProperty(self $request, string $name, mixed $value): void
{
    static $cache;

    $r = $cache[$name] ??= new \ReflectionProperty(self::class, $name);

    $r->setRawValue($request, $value);
}
```

In 8.2, `initialize()` assigns them directly, and raises a static flag that tells the hooks to skip the deprecation:

```php
// Symfony 8.2
self::$writingBags = true;
try {
    $this->request = new InputBag($request);
    $this->query = new InputBag($query);
    // ... 5 more bags
} finally {
    self::$writingBags = false;
}
```

And it's the little things like that, which make the little boosts:

| Worker Mode, PHP CPU per request | Symfony 8.1.11 | Symfony 8.2.0 |
|----------------------------------|---------------:|--------------:|
| `Request::createFromGlobals()`   |  3.4% (23 µs)  |  3.1% (17 µs) |

> _Note_: Read more about it here:<br>
> - [PR #67172 [HttpFoundation] Set the bags of requests and responses without reflection](https://github.com/symfony/symfony/pull/67172)

## Results {#results}

Same setup as [the previous article](/2026/11/06/blazingly-phpast-symfony-81.html#results-p3):
throttled to a quarter of a core (`--cpus=0.25`, 2 GB of RAM),
with an Overload Test (saturated, 3 min), taking turns between the two versions:

|          | Symfony 8.1.11            | Symfony 8.2.0             | Gain   |
|----------|--------------------------:|--------------------------:|-------:|
| Classic  | 166 req/s (161, 170)      | 187 req/s (187, 186)      | +12.7% |
| Worker   | 618 req/s (642, 604, 608) | 693 req/s (722, 683, 674) | +12.1% |

That's a time per request of:

* **Classic: 5.35 ms (-0.67 ms)**, from 6.02 ms
* **Worker: 1.44 ms (-0.18 ms)**, from 1.62 ms

And in users handled (steps of 250 users, 5 min hold, p95 under 500 ms):

| Throttled locally | Classic Mode | Worker Mode |
|-------------------|-------------:|------------:|
| Symfony 8.1.11    |  1,250 users | 5,000 users |
| Symfony 8.2.0     |  1,500 users | 5,500 users |

That's one more step of 250 users in Classic Mode (+20%), and two in Worker Mode (+10%).

> _Note_: 8.1 handled one step less than in the previous article (1,500 and 5,250 users),
> so the TL;DR chart adds these steps on top of the previous article's numbers.

To see where the Classic Mode gain comes from, here's PHP's CPU per request
(profiled the same way as in the [Booting the Kernel section](#booting-the-kernel)):

| Classic Mode, PHP CPU per request   | Symfony 8.1.11 | Symfony 8.2.0 |     Saved |
|-------------------------------------|---------------:|--------------:|----------:|
| Booting the kernel                  |         128 µs |         77 µs |     51 µs |
| Creating the dispatcher             |          19 µs |          2 µs |     17 µs |
| Handle and terminate                |         991 µs |        964 µs |     27 µs |
| Runtime, sending, Excimer, etc      |         160 µs |        144 µs |     16 µs |
| **Total**                           |   **1,298 µs** |  **1,187 µs** | **-8.6%** |

> _Note_: The profiles are at 750 users rather than saturated like the Overload Test,
> so the -8.6% doesn't compare directly with the +12.7%.

* Booting the kernel:
    * 19 µs: the secrets vault is no longer created
    * 17 µs: the env vars no longer throw exceptions (in `preBoot()` and `FrameworkBundle::boot()`)
    * 1 µs: the bundles are instantiated on demand
* Creating the dispatcher:
    * 17 µs: the `CompiledEventDispatcher`
* Handle and terminate:
    * 32 µs: the runtime mode is no longer resolved,
      partly offset by noise elsewhere (e.g. the DBAL Connection going from 161 to 172 µs)

In Worker Mode the kernel and the dispatcher are only created once per worker,
so the 110 µs saved per request come from elsewhere:

* ~60 µs: the [garbage collection](#garbage-collection-in-the-runner)
* 10 µs: the [ErrorHandler's loggers](#error-handler-loggers) filtered once, instead of on every request
* 9 µs: the [controller attributes](#controller-attributes) cached, instead of read with Reflection on every request
* 6 µs: the [Request bags](#request-bags) set directly, instead of with Reflection
* 5 µs: the [matched route log](#matched-route-log) no longer calling `Request::getUri()`

The remaining ~20 µs is spread thin over many functions whose code didn't change, so I'd put it down to noise.

And on the real box (see the [Leaderboard](https://github.com/arjaythedev/twelve-dollar-server-challenge/blob/main/LEADERBOARD.md)):

| On the box            |  Users | req/s |    p95 |    p99 | Errors | CPU | CPU per request |      RAM |
|-----------------------|-------:|------:|-------:|-------:|-------:|----:|----------------:|---------:|
| php-symfony-gnugat v2 | 18,500 | 1,809 | 325 ms | 804 ms |  0.00% | 96% |          494 µs | 1,111 MB |
| php-symfony-gnugat v3 | 19,000 | 1,863 | 253 ms | 608 ms |  0.00% | 92% |          459 µs | 1,090 MB |

That's 7% less CPU per request, with lower latencies for more users.

> _Note_: v3 isn't only the upgrade: it also drops v2's own worker loop and goes back to Symfony Runtime,
> which registers Symfony's ErrorHandler again (see the previous article's [Experiments section](/2026/11/06/blazingly-phpast-symfony-81.html#experiments)).

All this goodness by just upgrading the framework!

## What About the Serializer? {#serializer}

> This array is no more! It has ceased to be (copied)!

Before JsonStreamer and DBAL took over, [phase 3 of the previous article](/2026/11/06/blazingly-phpast-symfony-81.html#results-p3)
was a textbook Symfony app: Doctrine entities, `$this->json()` and `#[MapRequestPayload]`,
so the Serializer ran on every read and every write.

Symfony 8.2 brings a batch of Serializer optimisations, so for those who'd rather not go as far as we did,
I've upgraded phase 3 from 8.1.11 to 8.2.0 and run the same micro-benchmark:

|                                             | Symfony 8.1.11 | Symfony 8.2.0 | Saved |
|---------------------------------------------|---------------:|--------------:|------:|
| `GET /feed`, Classic Mode                   |         766 µs |        681 µs |  -11% |
| `GET /feed`, Worker Mode                    |         380 µs |        342 µs |  -10% |
| `POST /posts`, Worker Mode                  |         199 µs |        187 µs |   -6% |
| Serializing the feed (20 posts)             |         252 µs |        215 µs |  -15% |
| ↳ reading the entities (incl. 20 `COUNT`s)  |         133 µs |        133 µs |       |
| ↳ the Serializer itself                     |        ~119 µs |        ~82 µs |  -31% |
| Deserializing a `CreatePostPayload`         |         4.6 µs |        3.4 µs |  -26% |

Serializing the feed calls the same getters on both versions (including one `COUNT` query per post for its likes),
so the gain is the Serializer's own work, about a third faster.

In Worker Mode that's nearly all of the 38 µs saved on `GET /feed`,
and in Classic Mode the rest is the booting, dispatcher and env var changes from the previous sections.

And with the Overload Test, same setup as in the [Results](#results), taking turns between the two versions:

|          | Symfony 8.1.11       | Symfony 8.2.0        | Gain   |
|----------|---------------------:|---------------------:|-------:|
| Classic  |  53 req/s (52, 53)   |  56 req/s (56, 56)   |  +6.7% |
| Worker   | 152 req/s (152, 152) | 180 req/s (185, 174) | +18.1% |

Worker Mode gains even more than our app did (+12.1%),
because the Serializer's savings come on top of the other 8.2 changes.

Classic Mode gains less, because a phase 3 request is much heavier
(Doctrine ORM, 766 µs instead of 131 µs in the micro-benchmark),
so the same booting and env var savings are a smaller part of it.

> _Note_: Read more about it here:<br>
> - [New in Symfony 8.2: Performance Improvements](https://symfony.com/blog/new-in-symfony-8-2-performance-improvements#faster-apis)<br>
> - [PR #66383 [Serializer] Reduce the per-attribute overhead of normalizing objects](https://github.com/symfony/symfony/pull/66383)<br>
> - [PR #66397 [PropertyAccess] Reduce the overhead of reading properties](https://github.com/symfony/symfony/pull/66397)<br>
> - [PR #66398 [Serializer] Don't create a property accessor per denormalized object](https://github.com/symfony/symfony/pull/66398)<br>
> - [PR #66399 [Serializer] Look up constructor parameters before property info when denormalizing](https://github.com/symfony/symfony/pull/66399)<br>
> - [PR #66400 [Serializer] Don't read class files when resolving the types of constructor parameters](https://github.com/symfony/symfony/pull/66400)<br>
> - [PR #66386 [PropertyInfo][Serializer][Validator] Warm up property info for the classes mapped by the serializer and the validator](https://github.com/symfony/symfony/pull/66386)<br>
> - [PR #66401 [TypeInfo] Parse the class docblock once when creating a type context](https://github.com/symfony/symfony/pull/66401)<br>
> - [PR #66402 [PropertyInfo] Create the inflector and the type resolver of `ReflectionExtractor` on first use](https://github.com/symfony/symfony/pull/66402)

> _Note_: JsonStreamer got faster too: its generated writers now write each object with a single concatenation,
> and buffer lists into 8 KiB chunks instead of yielding about two chunks per property
> ([PR #67335 [JsonStreamer] Buffer writes in generated stream writers](https://github.com/symfony/symfony/pull/67335)).
> That pays off on big lists, especially when streamed:
> the app only writes one object per `POST /posts` with it, which goes from 1.08 µs to 0.94 µs.

## Conclusion {#conclusion}

Who needs to optimise their app, when you can just wait for Symfony to do it for you?

Jokes aside, it's great to see the framework's internals getting faster release after release,
with every Symfony app benefiting from it for free.

> _Note_: Read more about it here:<br>
> - [Symfony 8.2 Showcase: One App, Three Versions](https://symfony.com/blog/symfony-8-2-showcase-one-app-three-versions)

On the real box, the upgrade took the app from 18,500 to 19,000 users on the
[Leaderboard](https://github.com/arjaythedev/twelve-dollar-server-challenge/blob/main/LEADERBOARD.md),
with 7% less CPU per request.

So what's left? Let's profile 8.2, same setup as before, starting with Worker Mode:

```
All PHP samples (Worker Mode, 750 users)                        100.0%
├── HttpKernel::handle                                           66.2%
│   ├── routing, firewall, listeners                             21.0%
│   │   ├── RouterListener (routing)                              8.8%
│   │   ├── Firewall, FirewallListener (security)                 5.9%
│   │   ├── other listeners, EventDispatcher itself               4.5%
│   │   └── ControllerAttributesListener                          1.7%
│   ├── GET /feed: PostController::feed                          19.2%
│   │   ├── SQLite (Statement::execute)                          14.1%
│   │   ├── DBAL around the query                                 3.1%
│   │   └── JsonResponse::__construct                             2.0%
│   ├── controller and argument resolvers, filterResponse        12.4%
│   │   ├── filterResponse (response listeners, finishRequest)    4.5%
│   │   ├── HttpKernel itself                                     2.8%
│   │   ├── ArgumentResolver::getArguments                        2.8%
│   │   └── ControllerResolver::getController                     2.3%
│   ├── GET /posts/{id}: PostController::show                     6.9%
│   ├── POST /posts/{id}/like: PostController::like               5.5%
│   └── POST /posts: PostController::create                       1.3%
└── Symfony Runtime's worker loop (outside of Symfony's kernel)  33.8%
    ├── worker loop (FrankenPHP's C code, superglobals)          15.8%
    ├── Response::send                                            8.9%
    ├── Kernel::boot (resets services between requests)           5.1%
    ├── Request::createFromGlobals                                3.1%
    └── Kernel::terminate                                         0.8%
```

As for Classic Mode:

```
All PHP samples (Classic Mode, 750 users)                       100.0%
├── HttpKernel::handle                                           80.5%
│   ├── routing, firewall, listeners                             22.1%
│   │   ├── other listeners, EventDispatcher itself               6.8%
│   │   ├── RouterListener (routing)                              6.4%
│   │   ├── Firewall, FirewallListener (security)                 5.2%
│   │   └── ControllerAttributesListener                          3.6%
│   ├── controller instantiation                                 18.5%
│   │   └── DBAL Connection service                              14.5%
│   │       └── ConnectionFactory::initializeTypes                7.4%
│   ├── GET /feed: PostController::feed                          15.8%
│   ├── argument resolver, filterResponse                        10.8%
│   ├── GET /posts/{id}: PostController::show                    10.0%
│   ├── POST /posts/{id}/like: PostController::like               2.8%
│   └── POST /posts: PostController::create                       0.5%
└── outside of Symfony's kernel                                  19.5%
    ├── Kernel::preBoot, boot, getHttpKernel                      6.7%
    ├── HttpKernelRunner::run (flushing the response)             6.6%
    ├── Excimer (the profiler itself)                             2.1%
    ├── Runtime, autoload                                         1.7%
    └── Response::send, Kernel::terminate, Request                2.5%
```

Booting the kernel went from 11.3% to 6.7%, `%env()%` from 7.7% to 2.6%,
and creating the EventDispatcher from 1.5% to 0.1%.

> _Note_: 8.1 was re-profiled in the same session, the intro's numbers are from the previous article.

What's left to optimise is now:

* Worker Mode:
    * routing, security and the other listeners (21.0%)
    * FrankenPHP handing each request over to PHP (15.8%)
    * building the Request and sending the Response (12.0%)
    * resolving the controller and its arguments, then preparing the response (12.4%)
* Classic Mode:
    * DoctrineBundle creating the DBAL Connection (14.5%), half of it registering the DBAL types (7.4%):
      that's now the biggest single cost of rebuilding the kernel on every request
    * routing, security and the other listeners (22.1%)
    * booting the kernel (6.7%)

Looks like it's time to wait for Symfony 8.3!
