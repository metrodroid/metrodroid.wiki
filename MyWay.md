![MyWay](https://github.com/micolous/metrodroid/raw/master/cardimages/android/drawable-hdpi/myway_card.png)

**MyWay** is the public transit card in use in the Australian Capital Territory.  It is nearly identical to [[SmartRider]] (used in Perth, WA, AU).

The cards a Mifare Classic 1K, and do not have any freely readable sectors.  You will need to crack the encryption keys to read this card.

Metrodroid 2.9.30 reads this card format, but only as a [[Mifare Classic Fallback Reader]]. Metrodroid 2.9.31 detects the card format by which keys are in use, which is only possible with scans made by this version and later.

All numbers on the card are stored as little-endian.

Prototype reader (Python): https://gist.github.com/micolous/123ac1b7c3e9fb389e259ccd63df7992

## Key diversification

There are two keys that are always the same on _every_ card:

* Sector 0 Key A: Standard Key 1
* Sector 4-9 Key A and B: Standard Key 2

There are other keys used on other sectors of the card, which are unique to each card:

* Sector 1-3, 10-15 Key A: Unique Key 1
* Sector 0-3, 10-15 Key B: Unique Key 2

In order to read useful data from the card, you will need to crack either all Key A or all Key B.

## Block layout

See [[SmartRider]].