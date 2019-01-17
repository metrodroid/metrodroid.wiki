**Snapper** is the ticketing system used in Wellington, and a number of other towns in New Zealand.

There are two types of cards:

* **Snapper classic**: These are MIFARE Plus SL3 cards, and [[not readable by Metrodroid|Unsupportable cards]]. These were issued before ~2015, but still usable.

* **Snapper plus**: SmartMX cards with an application that looks like [[T-Money]] (South Korea). These have a `+` symbol in the top right corner of the card, and are issued since ~2015.

This discusses the **Snapper Plus** exclusively.

Metrodroid detects this as a [[T-Money]] card, and show the balance (in cents) as KRW rather than NZD.


## Other notes

* Snapper also contributed to [[Leap]]'s mobile app (Ireland) -- but these are very different card systems.

* The `Snapper Feeder` (used by the MySnapper PC app) is an ACR122U USB dongle.

* The MySnapper and Snapper Mobile apps appear to proxy card communication to a remote server (over HTTP/SOAP), and then that remote server indicates travel history / travel passes / balances.  For Metrodroid, this isn't a valid strategy for reading a Snapper card.
