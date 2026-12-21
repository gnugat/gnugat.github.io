---
layout: post
title: "Symfony PHP faster than Laravel Rust"
description: >-
    Laravel says Laravel Rust has 18x the throughput of Laravel PHP.
    But is it really faster than Symfony PHP?
    Let's find out using Arjay's $12 server challenge.
image: /images/symfony-php-faster-than-laravel-rust-req-s.png
toc: true
tags:
    - symfony
    - frankenphp
    - reactphp
    - blazingly-phpast
---

On the 1st of December [Laravel announced Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust),
and on the 2nd of December [Laravel Go](https://laravel.com/blog/introducing-laravel-for-go).

Taylor Otwell, Laravel's creator, explained why on Twitter:

> "Even if PHP (and I still love PHP!) were as fast as Rust,
> it's broadly not taken seriously as a tech stack choice by the industry
> **and that will not change**."
> <br>
> [see tweet on twitter](https://x.com/taylorotwell/status/2128592605017788715)

> "Laravel Rust and Go are not only about speed
> they are about _languages that have a bright future_."
> <br>
> [see tweet on twitter](https://x.com/taylorotwell/status/2130285164559503526)

The PHP community is aware of the language's reputation and is working on improving it:

* [Brent Roose: PHP's biggest problem](https://stitcher.io/mail/archive/130)
* [PHP Foundation plan: Repositioning PHP](https://thephp.foundation/blog/2026/06/11/integrating-community-feedback-into-foundation-strategy-part2/)

From a business point of view I understand diversifying the risk,
but it seems Laravel isn't interested in investing in redeeming PHP's street cred,
and instead decided to go with the latest trends.

And so Laravel did what Laravel does best, a marketing stunt:
[Laravel Rust: 18x the throughput of Laravel PHP](https://laravel.com/blog/laravel-rust-benchmark).

Such wow. Much speed!

But is Laravel Rust really faster than Symfony PHP?

> **TL;DR**:<br>
> <br>
> - _Symfony (PHP, ReactPHP)_: 2,946 req/s [See #616](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/616)<br>
> - _Symfony (PHP, Swoole)_: 2,726 req/s [See #615](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/615)<br>
> - _Laravel Rust_: 2,165 req/s [See #604](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/604)<br>
> - _Symfony (PHP, FrankenPHP worker)_: 1,863 req/s [See #338](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/338)<br>
> - _Laravel Go_: 1,567 req/s [See #605](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/605)<br>
> - _Bash (socat, behind Nginx)_: 344 req/s [See #89](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/89)<br>
> - _Laravel (PHP, FrankenPHP worker)_: 246 req/s [See #603](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/603)<br>
>
> [See the full leaderboard](https://github.com/arjaythedev/twelve-dollar-server-challenge/blob/main/LEADERBOARD.md)
>
> <img alt="Bar chart of requests per second on the $12 server, with the highest number of users each app held for 5 minutes (p95 under 500 ms, p99 under 1 s, errors under 1%): Symfony on ReactPHP 30,000 users, Symfony on PHP Swoole 28,000 users, Laravel Rust 22,000 users, Symfony on FrankenPHP worker 19,000 users, Laravel Go 16,000 users, Bash 3,500 users, Laravel PHP on FrankenPHP worker 2,500 users" src="/images/symfony-php-faster-than-laravel-rust-req-s.png" width="100%" />

## Benchmarking

I ported Laravel's apps to the [Arjay $12 server challenge](https://www.youtube.com/watch?v=QGWKCaglSBI)
(I've done a couple of runs locally before submitting, both online / local numbers are shared in the Results section).

The goal is to create an app that:

* is an app that's an API for a micro blogging platform
* handles as many users as possible on a 1 vCPU, 2 GB RAM machine, with SQLite as the database and no cache
* holds for 5 minutes with p95 < 500ms, p99 < 1s and errors < 1%

> _Note_: the Laravel Benchmark ahd a very similar setup.

The load test uses Grafana's k6 (like Laravel's benchmark) to simulate a sustained load rather than bursts,
with X concurrent users each going through this loop:

1. load the feed (20 newest posts), "think" for 3 to 7 seconds
2. load a random post from the feed, "think" for 3 to 8 seconds
3. 15% chance to like the post, 2% chance to write a new post (both require authentication)
4. "think" for 5 to 15 seconds, and go back to 1

I've optimised the Symfony PHP app
(see [Blazingly PHPast Symfony 8.1](/2026/11/06/blazingly-phpast-symfony-81.html)),
it's supposed to be idiomatic though some choices might raise some arguments:
there's no Doctrine hydration, and no serializer (this is what I do in production).

## Results

I've spoiled the results in the TL;DR, but here they are again in more details:

| Entry                           |  Users | Req/s |    p95 |     p99 | Errors |      RAM |
|---------------------------------|-------:|------:|-------:|--------:|-------:|---------:|
| Symfony PHP (ReactPHP)          | 30,000 | 2,946 | 106 ms |  234 ms |     0% |   580 MB |
| Symfony PHP (Swoole)            | 28,000 | 2,726 | 352 ms |  514 ms |     0% |   287 MB |
| Laravel Rust                    | 22,000 | 2,165 | 4.0 ms | 11.7 ms |     0% |   420 MB |
| Symfony PHP (FrankenPHP worker) | 19,000 | 1,863 | 253 ms |  608 ms |     0% | 1,090 MB |
| Laravel Go                      | 16,000 | 1,567 | 236 ms |  602 ms |     0% |   721 MB |
| Bash (socat, behind Nginx)      |  3,500 |   344 |  18 ms |   43 ms |     0% |   107 MB |
| Laravel PHP (FrankenPHP worker) |  2,500 |   246 |  55 ms |   98 ms |     0% |   348 MB |

> _Note_: the Bash entry isn't mine, but I added it for the lolz.

To see how each entry behaves near its limit, I ran them all again on my laptop:
one core of an M4 Max throttled to a quarter (`--cpus=0.25`) with 2 GB of RAM,
and k6 running in its own container on the other cores.

Each run follows the challenge's procedure
(fresh server, 1,000 users warm-up, 1 minute ramp-up, 5 minutes hold, 30 seconds ramp-down, same thresholds),
and I searched each limit in steps of 250 users, then confirmed it with a second run.

**The numbers below come from my laptop**: they can't be compared with the table above, only with each other.

| Entry                            |  Users | Req/s |    p95 |    p99 | Errors |  CPU |      RAM |
|----------------------------------|-------:|------:|-------:|-------:|-------:|-----:|---------:|
| Symfony PHP (ReactPHP)           | 45,750 | 4,219 | 303 ms | 428 ms |     0% |  27% | 0.68 GiB |
| Symfony PHP (Swoole)             | 44,500 | 4,085 | 487 ms | 623 ms |     0% |  27% | 0.78 GiB |
| Symfony PHP (FrankenPHP worker)  | 30,000 | 2,768 | 479 ms | 590 ms |     0% |  26% | 1.40 GiB |
| Laravel Rust                     | 29,750 | 2,777 | 1.7 ms |   3 ms |     0% |  23% | 0.42 GiB |
| Laravel Go                       | 23,250 | 2,152 | 334 ms | 622 ms |     0% |  26% | 0.95 GiB |
| Symfony PHP (FrankenPHP classic) | 10,250 |   941 | 381 ms | 516 ms |     0% |  27% | 0.53 GiB |
| Laravel PHP (FrankenPHP worker)  |  3,250 |   303 | 146 ms | 268 ms |     0% |  26% | 0.25 GiB |

> _Note_: CPU is the server's median CPU during the hold, out of a 25% quota,
> so 26-27% means the server used all of it.

Every entry failed on p95 when adding 250 users above their score,
which tells us the memory isn't a constraint, the apps are all CPU bound.

Locally for some reason the Symfony PHP (FrankenPHP worker mode)
scored higher than the Laravel Rust.

Let's see if we can understand why.

### Symfony ReactPHP

[ReactPHP](https://reactphp.org/) is a set of libraries for event driven, non blocking I/O:
an event loop (`react/event-loop`), sockets (`react/socket`), an HTTP server (`react/http`),
and more, all in pure PHP.

With it, the app is started once and stays in memory between requests,
and a single PHP process holds all the connections:
the event loop only hands a connection to the app once its request has arrived,
so no time is spent waiting on the network.

From 44,000 to 44,750 users, p95 stayed between 23 and 31 ms,
with the CPU usage rising to its limit of 25%.

Once the (quarter allocated) CPU was saturated, p95 rose fast: 303 ms at 45,750 users.

At 46,000 users, p95 rose to 508 ms and p99 to 1.02 s.

It held 54% more users than Laravel Rust (45,750 against 29,750).

---

This pure PHP app beats all my submissions,
but I wouldn't go with ReactPHP in production.

An event loop based app isn't typically the idiomatic PHP app,
for example in this submission we don't really make any async calls in the app.

I'd personally stick with an official runtime.

### Symfony Swoole

[Swoole](https://github.com/swoole/swoole-src) is a PHP extension written in C++
that provides an HTTP server, an event loop, coroutines, and more.

So it's like ReactPHP, but written in C++ _for speeeeeeeeed_.

From 40,000 to 44,500 users, p95 rose steadily from 135 ms to 487 ms.

At 44,750 users, it passed once (p95 439 ms) and failed when I ran it again (p95 516 ms),
and so did 45,000 users (473 ms, then 562 ms).

It held 50% more users than Laravel Rust (44,500 against 29,750),
and 48% more than the same Symfony app on FrankenPHP worker mode (44,500 against 30,000).

---

Swoole is quite popular in benchmarks,
but for the same reason as for ReactPHP I wouldn't recommend it for production.

Counter intuitively, the use of C++ didn't make it faster than a pure PHP implementation,
our first clue that maybe what sounds logical in the language choice isn't necessarily true.

### Laravel Rust

[Laravel Rust](https://laravel.com/rust) is a Rust framework from Laravel
(models with relationships and eager loading, a router, guards, validation),
built on [Axum](https://github.com/tokio-rs/axum) for HTTP and [Tokio](https://tokio.rs/) for the event loop.

So it is quite similar in terms of architecture to ReactPHP and Swoole,
as it's fully async with an event loop,
but it should be so much faster because it's a compiled language, right?

Up to 29,750 users, p95 stayed between 1.5 and 2.1 ms, which is quite small!

Such smol!

The CPU usage was between 20 and 23%, below its limit of 25%.

Then, suddenly, for 250 more users (30,000 users), p95 jumped from 2.1 ms to 1.46 s (p99 to 1.61 s)!!
Yet for some weird reason the CPU usage was still under its limit (24%).

Looooong p95, is very long!

Every failing run had a p95 between 1.46 s and 4.73 s,
and even more surprisingly it passed once at 30,250 users (p95 1.73 ms),
but failed again 30 minutes later (p95 2.03 s).

So near the limit we start losing the stability,
but the problem is that there's no warning as to where the limit is.

---

I use with Rust at work (as well as PHP), and I really like that language:
enums, match statements, Algebraic Data Type (`Result<T, E> { Ok(T), Err(E) }`) and pattern matching
are all language features I appreciate and would love to have in PHP.

The good new is, in PHP:

* we already have [enums](https://www.php.net/manual/en/language.types.enumerations.php)
* we already have [match statements](https://www.php.net/manual/en/control-structures.match.php)
* currently work in progress is [ADT](https://wiki.php.net/rfc/tagged_unions)
* also work in progress is [pattern matching](https://wiki.php.net/rfc/pattern-matching)

Rust is a great language that makes sense in memory safe critical environments,
such as Operating Systems, Browsers and even programming languages
(PHP and Python interpreters are written in C).

It also makes sense in CPU intensive work, for example syntax highligting in `bat`,
regex matching in `ripgrep`.

But it doesn't make sense to pick it just because "it's blazingly fast",
for example ripgrep is faster than grep which is written in C,
not because it's written in Rust but because it's written smarter
(uses gitignore to scan less files, regex engine stops at first match, etc).

I think before picking Rust for web development, we should ponder if we're okay with:

* struggling to decide between 23 string types
* having an 8 minute long compilation time to tell you your code isn't type safe
  (PHPStan does that in 30 seconds in PHP btw)
* generating 42 GiB artifacts on your SSD for you to clean weekly by running `cargo clean`

### Symfony FrankenPHP worker mode

[FrankenPHP](https://frankenphp.dev/) is the new [official PHP app server](https://github.com/php/frankenphp),
written in Go and built on the [Caddy](https://caddyserver.com/) web server (with the PHP interpreter embedded in it).

It replaces PHP-FPM which was written in C.

In worker mode, the app is started once per worker and stays in memory between requests:
Go holds all the connections, and hands each complete request to a PHP worker,
which handles one request at a time (my submission keeps FrankenPHP's default of 2 workers).

From 27,000 to 30,000 users, p95 rose steadily from 224 ms to 479 ms.

At 30,250 users, p95 rose to 524 ms (p99 628 ms).

It used the most memory, more than three times as much as Laravel Rust (1.40 GiB against 0.42 GiB).

Oh noes! The memories!!

Ah but don't panic! It doesn't matter when the app is **CPU bound**,
it's well under the 2 GiB limit, so it's all good.

One does not simply run out of 2 GB RAM.

---

FrankenPHP would be my recommandation for production PHP apps,
the worker mode requires you to have a stateless app,
so your services in the Dependency injection Container should only have properties that contain other services,
or at least no property values that should change between requests
(don't store a user ID that could leak on another user's Request),
nor arrays used for Memoization which can grow uncontrollably.

If you need a stateful service then make it implement the `ResetInterface`,
to allow Symfony to reset it before handling a new HTTP Request.

### Laravel Go

[Laravel Go](https://laravel.com/go) is a Go framework from Laravel
(models with relationships and eager loading, a router, guards, validation),
built on Go's standard `net/http` server.

The app is compiled, started once, and one process holds all the connections:
each connection gets its own goroutine (a lightweight thread managed by Go),
and Go's runtime only wakes it up once data has arrived on the connection.

That's the same server FrankenPHP uses (through Caddy), but here the app code runs in the goroutine itself,
instead of being handed over to a PHP worker.

At 23,250 users, p95 was 295 and 334 ms (two runs).

At 23,500 users, p95 rose to 509 ms (p99 888 ms),
then kept rising with more users: 662 ms at 23,750 and 1.46 s at 24,250.

Its p99 was further from its p95 than for Symfony on FrankenPHP worker mode:
1.7 to 1.9 times the p95, against 1.2 to 1.5 times.

---

I haven't written any Go code, but this is something I'd love to do in the future.

With FrankenPHP, there's definitely a friendly bridge open between PHP and Go developers.

Its philosophy is to keep things simple,
and Go developers are famous for avoid using frameworks at all costs. 

So I'm not sure why a fullstack framework or ORM would make sense in Go.

### Symfony FrankenPHP classic mode

This one isn't an entry in the challenge but I wanted to run it for fun.

It's an important metric because it's equivalent to PHP-FPM,
which is I think what the majority of production PHP apps run on.

In classic mode, Go still holds all the connections and hands each complete request to a PHP thread,
but PHP starts from scratch on every request:

1. Symfony boots
2. handles the request
3. it sends the response back
4. and then everything is thrown away, go back to 1

Because the app is created from scratch on every new request,
there's no need to worry about state anymore.

From 8,000 to 8,750 users, p95 stayed between 3 and 14 ms,
with the CPU usage rising from 23% to its limit of 25%.

Once the CPU was saturated, p95 skyrocketed:

* at 9,750 users, p95 was 158 ms
* at 10,250 users, p95 was 381 ms
* at 10,500 users, p95 was 665 ms (p99 809 ms)

Unlike Laravel Rust, p95 didn't jump from milliseconds to seconds once the CPU was saturated:
it rose gradually over 2,000 users, so the limit could be seen coming.

### Laravel FrankenPHP worker mode

[Laravel](https://laravel.com/) is the PHP framework (models with Eloquent, a router, guards, validation),
and [Octane](https://laravel.com/docs/octane) is its package to run the app in worker mode,
on FrankenPHP, Swoole or RoadRunner.

So it's the same FrankenPHP worker mode as for the Symfony app,
with Octane resetting Laravel's state between requests,
and 4 workers instead of 2 (as in Laravel's benchmark).

At 3,250 users, p95 was 146 and 157 ms (two runs).

At 3,500 users, p95 rose to 542 ms (p99 753 ms):
that's 3.5x more latency with 250 more users.

---

What blows my mind is that this is using FrankenPHP worker mode,
and yet it's 3x slower than the Symfony app on FrankenPHP classic mode.

## Conclusion

So there we go, marketing stunt to bring PHP back to the <del>home</del> front page:

**Symfony PHP faster than Laravel Rust (and faster than Laravel Go)!**

But Laravel can do better, if it's given the proper love and care it and its community deserve,
we can see that in other entries on the leaderboard which show how much further it can go in each language
([see the full leaderboard](https://github.com/arjaythedev/twelve-dollar-server-challenge/blob/main/LEADERBOARD.md)):

<img alt="Bar chart of requests per second on the $12 server, with the highest number of users each app held for 5 minutes (p95 under 500 ms, p99 under 1 s, errors under 1%): Rust with Axum 71,000 users, plain PHP on Swoole 71,000 users, Symfony on ReactPHP 30,000 users, Symfony on PHP Swoole 28,000 users, Go with Gin 27,000 users, Laravel Rust 22,000 users, Symfony on FrankenPHP worker 19,000 users, Laravel Go 16,000 users, Ruby on Rails 9,000 users, Bash 3,500 users, Laravel PHP on FrankenPHP worker 2,500 users" src="/images/symfony-php-faster-than-laravel-rust-leaderboard.png" width="100%" />

In the leaderboard, apps that scored the highest,
including the [plain PHP Swoole](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/24) entry in this chart,
did so by dropping the framework at the cost of maintainability:

* the top entry is a [Rust app](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/264)
  with `io_uring` and it held 310,000 users, 14.1x more than Laravel Rust (22,000),
  **by hand writting a HTTP parser, JSON reader and writer, and reads that walk SQLite's B-tree directly**
* the plain PHP app on Swoole held 71,000 users, 28.4x more than Laravel PHP (2,500),
  **with one single 252 lines file, no routing, no validation nor dependency injection**

The entries that kept an idiomatic (and sustainable) approach with a framework are closer to what the Laravel apps do,
yet are much faster:

* the [Rust app with Axum](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/140)
  held 71,000 users, 3.2x more than Laravel Rust (22,000)
* the [Go app with Gin](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/103)
  held 27,000 users, 1.7x more than Laravel Go (16,000)
* the [Ruby on Rails app](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/2)
  held 9,000 users, 3.6x more than Laravel PHP (2,500)

> _Note_: the Axum app commits its writes in batches:
> one writer thread collects the writes that arrive within 5 ms,
> and commits them in one transaction with a single fsync.<br>
> <br>
> There's an Axum app submission without batching that held 24,000 users,
> close to Laravel Rust's 22,000.<br>
> <br>
> It's a trade off because it makes each write wait up to 5 ms before its response,
> and it needs one process that sees every request.<br>
> <br>
> This is possible with ReactPHP or Swoole, but not with PHP-FPM or FrankenPHP workers,
> where each worker handles one request at a time
> (see [Committing writes in batches](#committing-writes-in-batches) for what FrankenPHP's background workers could change).

To close that gap the Laravel team could profile the framework code and optimise its hot paths,
like [Nicolas Grekas did with the Symfony Framework](https://symfony.com/blog/symfony-8-2-showcase-one-app-three-versions).

I think my biggest beef with the whole thing is how this was "marketed",
the Laravel Team should have done better, with something like:

_Laravel PHP is welcoming two little siblings: Laravel Rust and Laravel Go.<br>
Three strong languages, **one community**._

Because at the end of the day,
the choice of your tech stack in your next project shouldn't be based on some viral benchmark,
but on how much its core team cares about it and its community.

### Breaking PHP boundaries

The [71k users Axum app](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/140)
commits its writes in batches (also called group commit):
one writer thread collects the writes that arrive within 5 ms,
runs them in one SQLite transaction with a single fsync, then answers each request.

> _Note_: Another [Axum entry without batching](https://github.com/arjaythedev/twelve-dollar-server-challenge/pull/476),
> held 24,000 users, close to Laravel Rust's 22,000.

For that, one piece of code has to see the pending writes of every request at the same time.

In Go, that's a writer goroutine reading from a channel:
each handler sends its write with a reply channel and waits,
so Laravel Go could offer it in its database layer without changing the app code.

In PHP, it depends on the runtime.

With ReactPHP or Swoole, one process holds all the connections,
so the app can push each write with a promise into an array,
flush the array on a 5 ms timer in one transaction, then resolve the promises
(`pdo_sqlite` blocks, so the event loop stops during each commit,
but there's one fsync per batch instead of one per write).

But with PHP-FPM and FrankenPHP (both classic and worker modes),
each worker handles one request at a time and workers don't share memory:
if two users like a post at the same time,
each worker commits its own like separately.

Sad panda.

However this might change! Nicolas Grekas is currently working with FrankenPHP core team to add background workers:

* [#2617](https://github.com/php/frankenphp/pull/2617): background workers,
  PHP scripts that FrankenPHP runs in a loop on their own thread, outside the request cycle
* [#2635](https://github.com/php/frankenphp/pull/2635): shared state,
  a background worker publishes vars that any script reads with `frankenphp_get_vars()`
* [#2636](https://github.com/php/frankenphp/pull/2636): tasks,
  any script sends a `SentTaskHandle` to a namespace, and a background worker receives it, then completes it

With tasks, one background worker could own the SQLite connection, and the HTTP workers would send it their writes:

```caddyfile
worker {
	file writer.php
	type background
	num 1
	tasks db.write
}
```

```php
// writer.php: the only thread that writes to SQLite
$worker = FrankenPHP\BackgroundWorker::current();
$pdo = new PDO('sqlite:/var/lib/app/db.sqlite');
$worker->ready();

while ($worker->wait()) {
    $batch = [];
    while ($task = $worker->receive()) {
        $batch[] = $task;
    }
    $results = [];
    $pdo->beginTransaction();
    foreach ($batch as $task) {
        $results[] = runWrite($pdo, $task->getPayload());
    }
    $pdo->commit(); // one fsync for the whole batch
    foreach ($batch as $i => $task) {
        $task->complete($results[$i]);
    }
}

// in the controller, on an HTTP worker
$task = new FrankenPHP\SentTaskHandle('db.write', ['like', $postId, $userId]);
while (null !== $update = $task->read()) {
}
```

> _Note_: I wrote this sketch from the examples in the pull request descriptions,
> and haven't run it.<br>
> <br>
> It also leaves out error handling: with a savepoint per task,
> a failing write could abort its own task without rolling back the whole batch.

The batches form without a timer: while the writer commits one batch,
the next writes pile up in the queue, and `receive()` drains them all at once.

According to #2636, a task goes round in 5.5 µs on a GitHub runner with 4 vCPUs,
which is little next to an fsync.

And since there's only a single thread that writes,
the workers no longer compete for SQLite's write lock!

But there's a catch: the HTTP thread that sent the task blocks in `read()` until the batch commits,
so a batch can't hold more writes than there are HTTP threads.

My submission keeps FrankenPHP's default of 2 workers, so its batches would hold at most 2 writes.

Getting bigger batches would need more threads, and each one uses memory
(the Symfony app on FrankenPHP worker mode already used the most, 1.40 GiB locally).

In Axum, a request waiting for its commit is a paused task that costs a few bytes,
so one batch can hold the writes of thousands of requests.

To get around that catch, the HTTP side could run an event loop (ReactPHP, Revolt or amphp),
which #2636 was designed for:
a request waiting for its write is put aside while the loop serves other requests,
so hundreds of requests could wait at the same time, and the batches could grow like Axum's.

Just keep in mind that this is all Work In Progress at the moment and many things could change,
but isn't that exciting to see that PHP keeps breaking its boundaries?

Nicolas has made a couple of talks on the topic which you can watch on YouTube:

* [Le runtime PHP dont je rêve](https://youtu.be/O5-AJ3joR6A) (in French),
  given at Forum PHP 2026
* [FrankenPHP background workers: The PHP Runtime I want](https://youtu.be/we_VnX18RQw) (in English),
  given at API Platform Con 2026
* and [slides](https://live.symfony.com/wikipedia/talk#1) from his SymfonyCon Warsaw 2026 talk
