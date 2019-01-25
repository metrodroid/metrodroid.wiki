**Snapper** is the ticketing system used in Wellington, and a number of other towns in New Zealand.

There are two types of cards:

* **Snapper classic**: These are MIFARE Plus SL3 cards, and [[not readable by Metrodroid|Unsupportable cards]]. These were issued before ~2015, but still usable.

* **Snapper plus**: SmartMX cards with an application that looks like [[T-Money]] (South Korea). These have a `+` symbol in the top right corner of the card, and are issued since ~2015.

This discusses the **Snapper Plus** exclusively.

Metrodroid detects this as a [[T-Money]] card, and shows the balance (in cents) as KRW rather than NZD.

## Applications

### a000000003000000

The card responds to an empty `SELECT` "by name" with AID `a000000003000000`.  `a000000003` prefix is used by VISA, but VISA cards don't use this AID, and Snapper is not a VISA card.

Likely used by [the former Snapper retail payments function](https://www.snapper.co.nz/uh-ohno-more-coffee/).

This can also be explicitly selected by name.  The card responds to EMV `GET PROCESSING OPTIONS` request (`80a8000002830000`) with `6985` (conditions not satisfied).

### d4100000030001

This is a variant of the [[T-Money]] application:

* [[T-Money]] `GET BALANCE` (`90 4c 0000 04`) has the card balance in cents of the New Zealand Dollar.
* There is an additional `GET RECORD` command (`90 78 rr00 10`) which has unknown data. The Snapper mobile app tries to read this (records `0-f` , but appears to contain no data?
* Selecting the [[T-Money]] application to read file IDs doesn't work -- only SFI works

SFI files:

* `0x03`: trip data
* `0x04`: transaction data
* `0x06`: on an unused card this is all `00`, on a used card this has data.


## Other notes

* [Snapper also contributed](https://www.snapper.co.nz/snapper-going-global/) to [[Leap]]'s mobile app (Ireland) -- but these are very different card systems.

* The `Snapper Feeder` (used by the MySnapper PC app) is an ACR122U USB dongle.

* The MySnapper and Snapper Mobile apps appear to proxy card communication to a remote server (over HTTP/SOAP), and then that remote server indicates travel history / travel passes / balances.  For Metrodroid, this isn't a valid strategy for reading a Snapper card.
