![MyWay](https://github.com/micolous/metrodroid/raw/master/src/main/res/drawable-hdpi/myway_card.png)

**MyWay** is the public transit card in use in the Australian Capital Territory.  It is (supposedly) a similar system to [[SmartRider]] (used in Perth, WA, AU).

The cards a Mifare Classic 1K, and do not have any freely readable sectors.  You will need to crack the encryption keys to read this card.

Metrodroid 2.9.30 reads this card format, but only as a [[Mifare Classic Fallback Reader]]. More samples are needed to make this reader more reliable and possibly implement without requiring the fallback reader.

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

Sector | Block | Content
------ | ----- | --------------------
0      | 1-2   | Card header
2-3    | 0-2   | Latest transactions / balance
4-9    | 0-2   | Empty
10-12  | 0-2   | Transaction records


## Header (Sector 0)

### Block 1

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
6     | 10   | 5      | Serial number (hex-encoded)

## Latest transactions

### Block 2

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
5     | 6    | 2      | Last fare charged (in cents)
7     | 8    | 2      | Balance (in cents)

## Transaction records

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
3     | 6    | 4      | Timestamp, stored in seconds since 2000-01-01 00:00
7     | 7    | 1      | Tap on: `0x10`, Tap off: `0x00`
8     | 11   | 4      | Route number, stored as ASCII. Route numbers less than 4 characters are stuffed with NULLs
13    | 14   | 2      | Trip cost (in cents)
