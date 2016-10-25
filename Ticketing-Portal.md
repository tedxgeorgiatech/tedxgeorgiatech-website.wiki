Our ticketing portal is a version of [Alf.io](https://alf.io) hosted on [Heroku](https://heroku.com) and backed by Heroku Postgres. If you need direct access to this instance or want to take it over, please get in contact with [Akshay Easwaran](https://github.com/akeaswaran). 

Provided below is a guide to common functions and quirks on the ticketing portal.
- [Overview](#overview)
- [Creating an Event](#creating-an-event)
- [Viewing Event Details](#viewing-event-details)
- [Email and Plugin Logs](#email-and-plugin-logs)
- [Event Check-In](#event-check-in)
- [Administrator Configuration](#administrator-configuration)
- [Known System Quirks](#known-system-quirks)

---

## Overview

As previously mentioned, our ticketing portal is a Heroku-hosted version of [Alf.io](https://alf.io/), a European-based open-source ticketing platform that can be deployed to a variety of backend services. Alf handles a lot of things for us, like ticket PDF generation, event creation, event listings, and email reminders for tickets and events. Alf also supports plugins for MailChimp, so individuals who purchase tickets for a specific event can be _automagically_ added to MailChimp lists for additional reminders or email campaigns. If you'd like to learn more about how Alf works, check out its [GitHub repo](https://github.com/exteso/alf.io).

Alf is somewhat complicated to stand up, but once it's up and running, it is a very powerful event and ticket management tool. From the admin portal, TEDx organizing team members can create events, track statistics about ticket sales, and send emails to listed event participants all very easily. The UI isn't the most pretty, sometimes the site can get a little glitchy, and the site has its own quirks and UX bugs, but it is a perfect and simple solution for our needs.

## Creating an Event

Creating an event on Alf is not too hard. Log in to the admin portal with your provided credentials, and select "create new event" under the **Registered Events** heading. Fill in the required information, select the TEDxGeorgiaTech organization as the event's _Owner Organization_, and provide a small header image/logo for the event. Please note that event locations should be addresses and not colloquial names/references (IE: use "755 Hank Aaron Drive SE, Atlanta, GA" rather than "Turner Field"), as the site uses Google Maps to determine the timezone of the event and display a static image of the event's location on a map. 

For payments, declare how many tickets will be sold and specify if there will be a cost for event tickets. If there will be, fill in the required information for pricing. Please note that the United States doesn't do VAT, so this field should be filled in as 0. Then, select your preferred payment methods. If one is listed as unavailable and you would like to get it enabled, please let a TEDx Director or a webmaster know. 

Ticketing is mostly straight-forward. Determine what categories of seats you plan to offer and how many seats will be allotted to each category. You will also want to specify how long tickets for a category are valid; this should usually be from the current date/time to the end date/time of the event itself. It's also recommended that you select "limited seats" and specify a defined allotment of seats for each category, rather than allow the category allotment to "grow dynamically".

After this, determine what data you want to collect from people who register. By default, we collect the names and emails of every event participant, but depending on the event, you may want to collect t-shirt sizes, notes, etc. 

After you've finished filling in all of this information, click Save at the bottom of the page. Sometimes, depending on your screen size, this button is hidden off to the right size - if that is the case, scroll to right to make it visible. If all of your information is valid, your event will be saved and you will be taken to the event's detail page; if not, you'll remain on the same event creation page and the field with an error will be outlined in red. However, sometimes, the page will not scroll up to the exact location of the error; in this case, you may have to go field by field and look for which one is empty or invalid. Once the event is saved, you must publish the event using the "Publish" button on the event detail page in order to make it appear under our event listings on https://tedxgt-ticketing.herokuapp.com/.  

## Viewing Event Details
_Coming soon..._

## Email and Plugin Logs
_Coming soon..._

## Event Check-In
_Coming soon..._

## Administrator Configuration 
_Coming soon..._

## Known System Quirks
_Coming soon..._

_Found any? [Add them to this page](https://github.com/tedxgeorgiatech/tedxgeorgiatech.github.io/wiki/Ticketing-Portal/_edit)._