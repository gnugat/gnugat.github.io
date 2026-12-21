---
layout: post
title: PHP generators and coroutines
description: "PHP generators pause a function and resume it where it stopped, and coroutines send values back into it: the Generator API with examples."
tags:
    - php
    - reference
---

> **Edit**: brought up to date on 2026-12-21: since PHP 7.0, generators can return a value
> (retrieved with `getReturn()`) and delegate to other generators with `yield from`.
> Since PHP 8.1, Fibers can also pause and resume a function.

[TL;DR: jump to the conclusion](#conclusion).

Since PHP 5.5, a function containing `yield` becomes an instance of the
[`Generator` class](http://php.net/manual/en/class.generator.php), which acts
like an iterator.

Each `yield` occurence marks a position. Calling `next` will move from the
current yield to the next one.

Thanks to the `send` method, the `Generator` class acts also as a corroutine:
you can send the returned value of the `yield` occurence.

Since PHP 7.0, a `Generator` function can also return a value,
which can be retrieved with `getReturn` once the generator has finished.

## Generator API

```php
class Generator
{
    public function current(); // The yielded value.
    public function key();

    public function valid(); // Has the iterator been closed?

    public function next(); // Resumes execution.
    public function rewind();

    public function send($value); // Sends the value to be returned by the current yield, and resumes execution.
    public function throw(Throwable $e); // Replaces the current yield with `throw $e;`

    public function getReturn(); // The returned value, once the generator has finished (PHP 7.0).
}
```

## Examples

### Simple example

```php
function direct_generator()
{
    yield 1;
    yield 'index' => 2;
}

$generator = direct_generator();
echo $generator->current(); // outputs 1
$generator->next();
echo $generator->current(); // outputs 2
echo $generator->key(); // outputs index

```

### Range example

The `foreach` loop internally calls `current`, `key`, `next` and `valid` methods:

```php
function xrange($start, $end)
{
    $value = $start;
    while ($value <= $end) {
        yield $value;
        $value++;
    }
}

foreach(xrange(1, 2) as $value) {
    echo $value; // outputs 1, then 2.
}
```

### Co-routine example

Calling the `send` method is like replacing the current `yield` with the given
value.

```php
function holy_grail_countdown($number)
{
    while (0 < $number) {
        $reset = (yield $number);
        $number = $reset ?: $number - 1;
    }
}

$c = holy_grail_countdown(5);
foreach ($c as $number) {
    echo "$number\n"; // outputs 5, then 2 and finally 1.
    if (5 === $number) {
        $c->send(3);
    }
}
```

### Return and delegation example

Since PHP 7.0, `yield from` yields all the values of another generator,
and evaluates to the value that generator returned:

```php
function inner()
{
    yield 1;
    yield 2;

    return 3;
}

function outer()
{
    $returned = yield from inner();
    yield $returned;
}

foreach (outer() as $value) {
    echo $value; // outputs 1, then 2, then 3.
}

$generator = inner();
foreach ($generator as $value) {
}
echo $generator->getReturn(); // outputs 3
```

> **Note**: since PHP 8.1, [Fibers](https://www.php.net/manual/en/language.fibers.php)
> can also pause and resume a function, from anywhere in its call stack,
> without having to turn it into a generator.

## Links to use cases

I've first encountered generators and couritines in Python a long time ago, but
never really grasped its utility.

It's only recently that I've found some articles describing some usefull use
cases, so I'm just going to share them with you:

* [co-routines as an alternative to state machines](http://eli.thegreenplace.net/2009/08/29/co-routines-as-an-alternative-to-state-machines/)
* [Cooperative multitasking using co-routines in PHP](http://nikic.github.io/2012/12/22/Cooperative-multitasking-using-coroutines-in-PHP.html)
* [Python generators and co-routines](http://stackoverflow.com/a/1347772)
* [What generators can do for you](http://blog.ircmaxell.com/2012/07/what-generators-can-do-for-you.html)
* [Coroutines in C](http://www.chiark.greenend.org.uk/~sgtatham/coroutines.html)

Another helpful resource would be the [PHP's RFC](https://wiki.php.net/rfc/generators),
which I find more explicative than the actual documentation.

## Conclusion

Generators allow you to pause the execution of a function and resume back to
where it stopped. Coroutines allow you to send a value while resuming back to
it!

If you have any comments or questions, feel free to notify me on
[Twitter](https://twitter.com/epiloic).
