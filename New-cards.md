# Supporting new cards

**tl;dr** Supporting cards is very difficult, and **simply asking for it by name is not enough.**

While there are few companies who offer contactless public transport ticketing systems (ACS, Cubic, ERG), they all have different customisations for each client (agency).

This means that cards in use at one agency will have a different format from the other, even if they are designed by the same company.  These local variations will fit local fare structures.  Repeat this for every city in the world!

This is what the data on a typical public transit smartcard looks like:

![Picture of card dump in hex editor](https://cloud.githubusercontent.com/assets/246847/12015925/e77f8efa-ad93-11e5-98f8-3b52863b7ee1.png)

In order for Metrodroid to work, the format of the card must be understood.

**There is no standard way** which is used to represent the data on your public transit smartcard.  Every card is different, in every city in the world.

I'm happy to help you out if you have some understanding of the format, but don't know how to turn that into Java code.

***

## Preliminary work

In order to add a new card, first it must be determined if the card is readable.

Many cards are locked or encrypted to prevent access to the data on the card.  There are tools which can break the encryption in some circumstances, but this is not guaranteed with newer cards.

Some cards don't have useful data on them at all.

## Data requirements

Next, the format of the card must be reverse engineered.  This is a extremely time consuming process, taking weeks of full-time work to complete, depending on the complexity of the data stored on the card.

In order to support a new card, the developer would need:

* Access to multiple cards

* Detailed trip logs for each of the cards

* To actually visit the city where the cards are used, in order to observe different states that the card is in, and different assertions (this often involves visiting different stations, or sitting on a train and making backups of the card)

In some rare circumstances, the public transit agency will document the card format.  This makes it significantly easier to support.  As an example of this, [HSL in Finland published documentation about their card format](http://dev.hsl.fi/#travel-card).

## A cry for help

If you are interested in reverse engineering cards, and want to write new providers, patches are happily accepted.  There are some useful tools to help in the "extra" folder in this source repository which will allow you to find the data's structure.

You may also be interested in [[the reverse engineering tools I've developed|Reverse engineering]].

## Ultimatums will be met with apathy

If you open a request for a new card, and the only information you provide is the name of it, this cannot not be worked on.  If you do not provide data, it will definitely not be worked on.  Please do some research first to find out if it is readable, and supply data.

Comments like this will be met with apathy:

* My city has X million people living in it!

* My city will be the next host of the Olympics!

* I will give you 1-star reviews if you don't!

* I live in [[Melbourne|Myki]], [which is the most liveable city in the world for 37 years in a row](http://www.abc.net.au/news/2016-08-18/melbourne-ranked-worlds-most-liveable-city-for-sixth-year/7761642), [[our public transit card|Myki]] cost more than [Burj Khalifa](https://en.wikipedia.org/wiki/Burj_Khalifa), so you must add support for it!!11one

## Looking online is cheating

This application will only reference data on the card itself.  If you must query a remote web service for information about the card, then it will not be supported by this program.

## What's next?

For more details on the status of specific upcoming cards, see [[Project Status]].