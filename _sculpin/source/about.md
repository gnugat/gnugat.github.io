---
layout: page
title: About
toc: true
---

Good murning! 👋 I'm Loïc (it's pronounced "low-eek", pronouns: he/his),
a Backend PHP / Symfony Engineer with over 10 years of experience
building scalable and reliable systems
for high-traffic environments (50k req/s) and regulated (insurance) environments.

I contribute to Open Source projects, mentor teams,
and maintain exceptional code quality through TDD / BDD practices.

My tech stack:

* **Backend**: PHP 8, Symfony 8, REST APIs, PostgreSQL, MySQL, RabbitMQ, Elasticsearch
* **Architecture**: Design Patterns, OOP, SOLID, Hexagonal Architecture, DDD, A/B Testing
* **Testing**: PHPUnit, TDD / BDD, PHPStan, Rector, PHP CS Fixer, phpspec, Behat
* **CI / CD & DevOps**: Git, GitHub Actions, Docker, AWS, Pulumi, LaunchDarkly, DataDog, Jenkins
* **Other languages**: Rust, Elixir, Python
* **Agile**: XP, Scrum, Kanban, Shape Up

My mantra:

> 🔄 Test, Code, Refactor and Repeat!

## 2004 to 2008 - Origins {#origins}

Everything started in 2004 when I decided to learn PHP / MySQL on my own,
to build my personal website (and online games... [hum](https://github.com/pyricau/bisouland) 👀).

I've always been hands on, even back then: I configured and assembled my PC,
on which I tried various GNU/Linux distributions
-- Linux from Scratch, Gentoo, but ultimately settled with Ubuntu.

That's when I started to develop a taste for the UNIX CLI, tinkering with bash,
and after that the terminal environment was always what's been suiting me the best.

Last but not least, I also got myself into python Programming,
with the great ambition of building desktop applications (ha!).

## 2008 to 2013 - University {#university}

In 2008 I started to study C and C++ at [EPITECH University](https://www.epitech.eu/),
and I graduated with a Master Degree in Computer Science in 2013.

Those were formative years, but in the end PHP was what attracted me the most,
so I had projects on the side to keep up to date, notably discovering the
world of frameworks.

## 2013 to 2014 - SensioLabs {#sensiolabs}

One particular framework caught my eye: [Symfony](https://symfony.com/),
as it allows the creation of decoupled code
(which means less risk of legacy / technical debt).

I became a big fan, and my dream was to work for its creator,
the web agency [SensioLabs](https://sensiolabs.com/).

This became a reality in 2013, as I took a PHP / Symfony Developer role there.

My projects there were:

* migrating legacy applications to more modern code and practices
* maintaining existing applications
* developing new projects
* coaching and mentoring

> I guess I write a lot about Symfony: [my Symfony articles](/tags/symfony/).

This was a time where I started attending PHP / Symfony meetups,
and make some personal projects Open Source on Github:

* [Redaktilo](https://github.com/gnugat/redaktilo)
  a line manipulation library
* [GnugatWizardBundle](https://github.com/gnugat-legacy/GnugatWizardBundle)
  Magically shrinks bundle installation steps into a single command
  _(Symfony Flex would later make it irrelevant)_

During my time there I got more familiar with eXtreme Programming, PHP, Symfony, MySQL and git.

About that last one, at the time I also read the book [Git Pro](https://git-scm.com/book/en/v2),
which truly was an eye opener for me.
After that, I became comfortable with rebases and resolving conflicts.

## 2014 to 2024 - Constant.Co {#constant-co}

While I loved working with SensioLabs and gained valuable experience there,
I discovered that consulting work didn't quite suit me.
I found myself wanting to belong to the company, team, and product I was working for.
I needed to identify with the mission and values rather than being an external consultant.

This realization led me to move to the UK in 2014,
where I started to work as a fullstack PHP/Symfony developer in a London startup:
[Constant.Co](http://constant.co/).

After a while there, I spotted an opportunity and pitched an idea to the CEO.
They asked me to create a POC, which I did, and it resulted in the company pivoting.

Suddenly, I became a Lead PHP Engineer, mentoring a team of two developers
(one senior, and one junior fresh from university).

> You can read more about my role there here:
> [My role as a Lead PHP Engineer](/2024/12/09/my-role-as-a-lead-php-engineer.html).

My role still involved hands-on development, but I specialised in writing APIs.

My projects there were:

* maintained a multi-tenant Shoppable Recipe website for a US based retailer
* specified, built, launched and maintained a more scalable multi-tenant Shoppable Recipe website,
  for retailers spanning across multiple timezones (US, UK, Australia)
* specified, built, launched and maintained the API for "Smart Product",
  which allowed to add the customer's product to the retailer's basket of the shopper's choice
* specified, built, launched and maintained the API for "Landing Space",
  which allowed customer to create and configure a "Landing Space" overlay as a destination for their ad campaigns,
  integrating with Smart Product to allow conversion
* specified, built, launched and maintained the API for "Campaign Redirector",
  a Rule Engine determining the best destination for visitor clicking on ads

This was a time where I continued attending PHP / Symfony meetups
(and even give some talks), as well as making more personal projects Open Source on Github:

* [Memio](https://github.com/memio/memio)
  A highly opinionated PHP code generator library
* [spec-gen](https://github.com/memio/spec-gen)
  A phpspec extension that improves its code generator
* [Symfony MicroFrameworkBundle](https://github.com/gnugat/micro-framework-bundle)
  replaces FrameworkBundle with bare minimum

During my time there I got more familiar with Scrum / Kanban, PostgresSQL, Solr, AWS and vim.

## 2024 to 2025 - Telum Media {#telum-media}

New opportunities in 2024 brought me to Telum Media as a Backend PHP/Symfony Engineer.

My projects there were:

* developed an automated monthly sales reporting system, streamlining business intelligence
* implemented two-factor authentication (TOTP), enhancing platform security

During my time there I got more familiar with Shape Up, PhpStorm, Elasticsearch and Docker.

Unfortunately I was made redundant for economic reasons just at the end of the year. 

## 2025 (1st half) - Bumble {#bumble}

Destiny matched me with Bumble, the House of Love company, in 2025.

As a Backend PHP Engineer, I got to behold the pure PHP / MySQL monolith backend,
which at first might not sound attractive,
but once you get to know it you'd be surprised how amazing it truly is. 

I was really impressed with how up to date the tech was kept
(PHP 8.4, for an application that was originally created in 2006).

My projects there were:

* specified, built, launched and monitored the "24h Spotlight feature",
  which involved close collaboration with Product Owners, Designers,
  Mobile Engineers and Data Analysts

I got to experience Continuous Delivery at scale
(the API is under high-traffic: 50k requests per second):
after identifying the areas that will be impacted by the feature during development,
you introduce some structure protected via A/B testing checks, and release that
as the first version.

Then you can iteratively add functionality, shipping each small part at an almost daily rate.
The deployment of each version is made gradually
(eg to 5% of specific markets, then 50%, then 100%).

And of course this was all possible thanks to a good test coverage,
and effective monitoring.

During my time there I got more familiar with CI/CD, A/B testing and Operational Monitoring.

Unfortunately, I was yet again made redundant for economic reasons in the middle of the year,
[as Bumble slashed 30% of its workforce](https://www.cbsnews.com/news/bumble-layoffs-workforce-whitney-wolfe-herd/).

## 2025 (2nd half) to today - Prima {#prima}

I quickly got welcomed into the fast lane, in September 2025,
at the Italian car insurance company [Prima](https://www.prima.it/).

As a Backend Engineer working on the Sales Flow,
my responsibility was to modernise the main 14 year old PHP / Symfony monolith,
as well as its Elixir and Rust microservices.

My projects there were:

* migrated Offer creation from a legacy Elixir service to the Symfony monolith:
  I had the Rust GraphQL gateway call both the old and the new endpoints and compare their results (shadow traffic),
  then I switched traffic over gradually with feature flags,
  and finally removed the old code path and the comparison tooling
* set up PHPStan from level 1 to level 8, as well as a process to fix errors team by team
* set up Rector (including in the CI) to refactor the codebase
  (add type declarations, use modern PHP syntax, upgrade Symfony and libs, remove dead code, etc),
  as well as introduce a process to apply new Set Lists team by team
* refactored the Guarantee Selection logic, first with the Specification and Strategy patterns,
  then as a rewrite behind a feature flag, with telemetry to compare it against the old version
* set up "Build Once": a single front-end artifact serves both staging and production,
  and production now promotes the staging Docker images instead of rebuilding them
* kept the platform up to date: upgraded to PHP 8.5, applied Symfony security patches,
  removed unused dependencies and fixed memory leaks in the workers (preparing for FrankenPHP worker mode)

During my time there I got more familiar with Rust, Elixir, LaunchDarkly, Pulumi and Rector.

---

<div class="row">
    <section class="six columns">
        <h3>Contact</h3>

        <ul>
            <li><a href="https://bsky.app/profile/loicfaugeron.bsky.social">🦋 Blue Sky</a></li>
            <li><a href="https://phpc.social/@loicfaugeron">🦣 Mastodon (phpc.social)</a></li>
            <li><a href="https://github.com/gnugat">🐙 Github</a></li>
            <li><a href="https://uk.linkedin.com/pub/loïc-faugeron/1a/a92/124">📎 LinkedIn</a></li>
        </ul>
    </section>

    <section class="six columns">
        <h3>Pet Projects</h3>

        <ul>
            <li><a href="https://github.com/ssc-php/dtk">DTK</a></li>
            <li><a href="https://github.com/memio/spec-gen">SpecGen</a></li>
            <li><a href="https://memio.github.io/memio">Memio</a></li>
            <li><a href="https://gnugat.github.io/redaktilo">Redaktilo</a></li>
            <li><a href="https://github.com/gnugat/micro-framework-bundle">Symfony MicroFrameworkBundle</a></li>
            <li><a href="https://github.com/gnugat/symfony-empty-edition">Symfony Empty Edition</a></li>
        </ul>
    </section>
</div>

<div class="row">
    <section class="twelve columns">
        <h3>Talks</h3>

        <ul>
            <li>
                <a href="https://speakerdeck.com/gnugat/symfony-nano-framework-a-cunning-plan">Symfony Nano Framework, a cunning plan</a>:
                <ul>
                    <li>15/05/17 <a href="https://www.meetup.com/symfony/events/239754603/">London Symfony meetup</a>, 76 attendees</li>
                </ul>
            </li>
            <li>
                <a href="https://speakerdeck.com/gnugat/spec-gen-phpspec-extension-for-better-code-generation">spec-gen, phpspec extension taking code generation to the next level</a> (lightning talk):
                <ul>
                    <li>19/10/16 <a href="https://www.meetup.com/symfony/events/234637757/">London Symfony meetup</a>, 95 attendees</li>
                </ul>
            </li>
            <li>
                <a href="https://speakerdeck.com/gnugat/event-driven-architecture">Event Driven Architecture</a>:
                <ul>
                    <li>06/10/16 <a href="https://www.meetup.com/phplondon/events/234064356/">PHP London</a>, 224 attendees</li>
                    <li>28/09/16 <a href="http://www.meetup.com/london-nodejs/events/231423533/">London NodeJs User Group</a>, 174 attendees ([video](https://www.youtube.com/watch?v=BwqouUxn-bg))</li>
                    <li>17/08/16 <a href="http://www.meetup.com/symfony/events/233256011/">London Symfony meetup</a>, 72 attendees</li>
                </ul>
            </li>
        </ul>
    </section>
</div>

<div class="row">
    <section class="twelve columns">
        <h3>Technical readings (books)</h3>

        <ul>
            <li><a href="https://www.amazon.com/dp/1718504446">2026: The Rust Programming Language - Carol Nichols, Steve Klabnik, Chris Krycho</a></li>
            <li><a href="https://www.amazon.com/dp/1942788991">2025: The Unicorn Project - Gene Kim</a></li>
            <li><a href="https://www.amazon.com/dp/1680501275">2024: Practical Vim: Edit Text at the Speed of Thought 2nd Edition - Drew Neil</a></li>
            <li><a href="https://www.amazon.com/dp/1950508943">2024: The Phoenix Project - Gene Kim</a></li>
            <li><a href="https://www.amazon.com/dp/1783287195">2014: Extending Symfony 2 Web Application Framework - Sebastien Armand</a></li>
            <li><a href="https://www.amazon.com/dp/9082120119">2013: A year with Symfony - Matthias Noback</a></li>
            <li><a href="https://www.amazon.com/dp/B0043D2E0E">2013: HTML5: Up and Running - Mark Pilgrim</a></li>
            <li><a href="https://www.amazon.com/dp/0321127420">2013: Patterns of Enterprise Application Architecture - Martin Fowler</a></li>
            <li><a href="https://www.amazon.com/dp/1593272820">2013: Eloquent JavaScript: A Modern Introduction to Programming - Marijn Haverbeke</a></li>
            <li><a href="https://www.amazon.com/dp/1430218339">2013: Git pro - Scott Chacon</a></li>
            <li><a href="https://www.amazon.com/dp/0132350882">2012: Clean Code - Robert C. Martin</a></li>
            <li><a href="https://www.amazon.com/dp/0135974445">2012: Agile Software Development, Principles, Patterns, and Practices - Robert C. Martin</a></li>
        </ul>
    </section>
</div>
