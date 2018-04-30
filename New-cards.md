# Supporting new cards

**There is no single standard way*️⃣** which is used to represent the data on your public transit smartcard.  Practically every card is different, in every city in the world.  There is a significant time investment required for each card, as well as hundreds of card dumps from different cards.

If you open issues here **only** asking for a card by name, not providing any information, or are otherwise "looking to generate interest in your city's system", _I will remove your issue and block you on GitHub⭐️_. You should try somewhere else to generate interest of someone who can help (eg: forums, city subreddits).

If you have information, and have made a reasonable effort to understand the format first, or need help using the tools I've written, I'm happy to work with you. :)

*️⃣ There are many standards for public transport ticketing at a data layer, and interoperability is often not mandated.

⭐️ I write this software for fun and release it for free. Beggars are not fun to deal with, and leech time that could be used to meaningfully improve the software or help more worthy causes. Blocked users continue to have source code access.

## What's on a card?

This is what the data on a typical public transit smart card looks like:

![Picture of card dump in hex editor](https://cloud.githubusercontent.com/assets/246847/12015925/e77f8efa-ad93-11e5-98f8-3b52863b7ee1.png)

These cards have around 1 - 4 kilobytes of storage space.  Sometimes it is made unreadable by authentication requirements on the card (but this can sometimes be cracked), or is encrypted at rest.

## What about ticketing system vendors?

While there are few companies who offer contactless public transport ticketing systems (eg: ACS, Cubic, ERG, Vix), they all have customisations for each of their _clients_ (that is, the transport agency).  The scope of those customisations varies depending on business requirements (eg: fare structures).

This means that cards in use at one agency can have a completely different format from the another, even if they are designed by the same ticketing vendor.  They can also make different data available.  For example, [[Opal]] and 2nd-generation [[Oyster]] cards are both built by Cubic on MIFARE DESFire, but Opal allows significantly more data access, and they have different data layouts.

There are different _generations_ of card systems in use, using physical different card technologies, sometimes simultaneously (eg: 1st and 2nd-generation [[Oyster]] cards).

There are systems where the operating contract has changed hands between vendors during the operational life.  For example, [[Clipper]] was developed by ERG (and many ERG designed fareboxes are in use), but is now maintained by Cubic (and most Value-Add machines are designed by Cubic).

There are also systems that have been built entirely from scratch (eg: [[Myki]]), just to make things more complex.

## Is a card supportable?

In order to add a new card, first it must be determined if the card is readable.

Many cards are locked or encrypted to prevent access to the data on the card.  There are tools which can break the encryption in some circumstances, but this is not guaranteed with newer cards.

Some cards don't have useful data on them at all.

## What data is required to support a card?

Once the data is accessible, it must then be understood so that it can be made human-readable.

This is a extremely time consuming process, sometimes taking weeks of full-time work to complete, depending on the complexity of the data stored on the card.

In order to support a new card, one would need:

* Access to multiple cards.

* Detailed trip logs for each of the cards.

* Some information about fare structures.

* To actually visit the city where the cards are used, in order to observe different states that the card is in, and different assertions (this often involves visiting different stations, or sitting on a train and making backups of the card).

In some rare circumstances, the public transit agency will document the card format.  This makes it significantly easier to support.  As an example of this, [HSL in Finland published documentation about their card format](http://dev.hsl.fi/#travel-card).  However, one would still need example data to test the code against with known values.

## A cry for help

If you are interested in reverse engineering cards, and want to write new providers, patches are happily accepted.  There are [[some useful tools to help in the "extra" folder|Reverse engineering]] in this source repository which will allow you to find the data's structure.

If you understand the format to the point you can either write some documentation and/or demo code that reads dumps from the cards, I'm happy to help get the code into Java and within Metrodroid's frameworks.  This normally needs a large amount of data for each format to validate edge cases: tens of card dumps from many cards for simple balance reading, hundreds of card dumps from many cards for more complex trip reading.

## Ultimatums will be met with apathy

If you open a request for a new card, and the only information you provide is the name of it, this cannot not be worked on.  If you do not provide data, it will definitely not be worked on.  Please do some research first to find out if it is readable, and supply data.

Comments like this will be met with apathy:

* My city has X million people living in it!

* My city will be the next host of the Olympics!

* I will give you 1-star reviews if you don't!

* I live in [[Melbourne|Myki]], [which is the most liveable city in the world for 37 years in a row](http://www.abc.net.au/news/2016-08-18/melbourne-ranked-worlds-most-liveable-city-for-sixth-year/7761642), [[our public transit card|Myki]] cost more than [Burj Khalifa](https://en.wikipedia.org/wiki/Burj_Khalifa), so you must add support for it!!11one

The issue tracker is not a forum for generating interest, and I will remove and block issues of this nature.  Try local communities or your city's subreddit instead.

## Looking online is cheating

If you must query a remote web service for information about the card, then it will not be supported by this program.

This application will only reference data on the card itself.  Most systems that allow online access have mandatory registration, and collect large amounts of personal information in the process.

## What's next?

For more details on the status of specific upcoming cards, see [[Project Status]].