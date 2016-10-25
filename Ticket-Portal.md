Our ticketing portal is a version of [Alf.io](https://alf.io) hosted on [Heroku](https://heroku.com). If you need direct access to this instance, please get in contact with [Akshay Easwaran](https://github.com/akeaswaran). 

Provided below is a guide to common functions and quirks on the ticketing portal.

## Overview

As previously mentioned, our ticketing portal is a Heroku-hosted version of [Alf.io](https://alf.io/), a European-based open-source ticketing platform that can be deployed to a variety of backend services. Alf handles a lot of things for us, like ticket PDF generation, event creation, event listings, and email reminders for tickets and events. Alf also supports plugins for MailChimp, so individuals who purchase tickets for a specific event can be _automagically_ added to MailChimp lists for additional reminders or email campaigns. If you'd like to learn more about how Alf works, check out its [GitHub repo](https://github.com/exteso/alf.io).

Alf is somewhat complicated to stand up, but once it's up and running, it is a very powerful event and ticket management tool. From the admin portal, TEDx organizing team members can create events, track statistics about ticket sales, and send emails to listed event participants all very easily. The UI isn't the most pretty, sometimes the site can get a little glitchy, and the site has its own quirks and UX bugs, but it is a perfect and simple solution for our needs.