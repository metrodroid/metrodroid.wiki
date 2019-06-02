**Cubic Nextfare** is a ticketing platform.  This document describes the format used by systems on Mifare Classic.

Generic support for cards on the Cubic Nextfare platform is added in Metrodroid 2.9.29.

These cards use Mifare Classic 1K for older versions, and Mifare Plus 1K (SL1) for newer cards.  The older MFC cards have the card number printed in black on the card.  The newer MFP cards have the number engraved in brown.

Encryption keys are unique for each sector and each individual card. Two cards on the same operator will have different keys.

All numbers on the card are stored as little-endian.

## Identifying a Cubic installation

### On the card itself

* Card serial numbers start with "0160", and have 16 digits. (eg: `0160 1234 5678 9012`)
* The card serial number can be printed (for older cards) or engraved (for newer cards).
* The [card magic identifier](#card-magic-identifier) on the card.

> **Note:** These only apply to Nextfare on MIFARE Classic. Newer systems use different numbering.

### Infrastructure

Cubic often uses similar infrastructure for different deployments, with minor variations. Devices have Cubic branding.

* Fareboxes / ticket validators:

  * No buttons: [BNE](https://commons.wikimedia.org/wiki/File:GoCard_Reader.jpeg)
  * With buttons: [LAX](https://commons.wikimedia.org/wiki/File:TAP_Machine.jpg) [MSP](https://flic.kr/p/BmVX7h) [MSP](https://flic.kr/p/7LGJty) [MSP](https://flic.kr/p/9WzwoG) 

* Ticket / value-add machines: [BNE](https://flic.kr/p/78HeZY) [BNE](https://flic.kr/p/5ethwW) [LAX](https://flic.kr/p/24og7Y1) [MSP](https://flic.kr/p/BmVX7h) [MSP](https://flic.kr/p/9WzwoG) [ORD](https://flic.kr/p/Gea8wf) [YVR](https://flic.kr/p/WTdiJs)

* Turnstiles / ticket gates:
  
  * LED + Dot Matrix display, paddles: [BNE](https://flic.kr/p/47NAZA) [LON](https://flic.kr/p/rRQMKV) [LON](https://flic.kr/p/PdDDmm) [SFO](https://flic.kr/p/DnF88p) [SFO](https://flic.kr/p/J62GVP)
  * Colour LCD, ADA version: [LAX](https://flic.kr/p/cKP7au)
  * Colour LCD, paddles: [LON](https://flic.kr/p/BUqoj8) [SYD](https://nnimgt-a.akamaihd.net/transform/v1/crop/frm/storypad-T2qzwWtn9D8xSkq8dmRgdc/6d6e0eed-2d29-4575-99d6-dd7abeb8dbac.jpg/r0_3_1200_678_w1200_h678_fmax.jpg)

> **Note:** This also applies to deployments where MIFARE Classic is _not_ used.

## Deployments (cities)

* [[Go card|Go (SEQ)]] (Brisbane / South East QLD, AU)
* [[Go-To Card|Go-To (Minneapolis)]] (Minneapolis, MN, USA)
* [[Transit Access Pass]] (Los Angeles, CA, USA)

### Former deployments

Confirmed:

* [[Breeze]] blue cards (Atlanta, GA, USA). Since replaced with DESFire.

Possible former deployments:

* [[SmarTrip]] (Washington, DC, installed 1999, Replaced with fully locked MiFare Plus SL3)
* ChicagoCard (changed to [[Ventra]])

### Unconfirmed, possible deployments ###

From Page 3 of [Introducing Cubic](https://www.cubic.com/Portals/0/Publications/IntroducingCubic-NorthAmerica.pdf) (deleted), [Cubic Corporation Overview Dec 2014](https://www.cubic.com/Portals/0/Files/Investor-Relations/Cubic_CS_December_FinalC.pdf) (deleted), [Cubic Transportation Systems Overview Brochure](https://www.cubic.com/sites/default/files/Cubic_CTS_Overview_Brochure.pdf)

* Charmcard (Baltimore, MA)
* Compass Card (San Diego)
* Miami Easy Card
* Modena, Italy
* PATCO Freedom Card
* EASY Card (Florida)

These all appear to have similar Value-Add machines to other Nextfare deployments.

### DESFire-based deployments

Following deployments are Cubic NextFare on DESFire **without freely readable sectors**:

* [[Breeze]] silver cards (Atlanta, GA, USA)
* Compass (Vancouver)
* PATH SmartLink
* [[Ventra]] (Chicago, IL, USA) - reusable cards with 19-digit card numbers

### Non-standard deployments

These systems were deployed by Cubic, but are different to other installations:

* [[Clipper]] (San Francisco, CA, USA) - possibly based on ERG
* Jojo (Sweden) uses RKF standard
* [[Opal]] (Sydney, NSW, AU) - Cubic is part of _Pearl Consortium_, uses a custom schema developed by/for TfNSW
* [[Oyster]] (London, UK):
  * 1st generation (MIFARE Classic) uses a custom block layout
  * 2nd generation (MIFARE DESFire) is [[fully locked|unsupportable cards]], and has a different file layout and card numbering to other [[Cubic Nextfare MFD]] systems.

These are different, and have custom data layouts with some freely-readable data:


## Block layout ##

Sector | Block | Content
------ | ----- | --------------------
0      | 1     | Card magic identifier
0      | 2     | Secondary magic identifier
1      | 0-1   | Balance
1      | 2     | Configuration
2      | 0-2   | Top-up
3      | 0-2   | Travel Pass
5-8    | 0-2   | Tap record

## Card magic identifier

Block 1:

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
1     | 8    | 8      | Magic: `16 18 1A 1B 1C 1D 1E 1F`
9     | 15   | 6      | System Identifier

### System Identifiers

Identifier     | System
-------------- | -----------------------------------------
`010101010101` | [[Transit Access Pass]], [[Breeze]], [[Go-To (Minneapolis)]] (see below)
`202122230101` | [[Go card|Go (SEQ)]] (old cards)
`5A5B20212223` | [[Go card|Go (SEQ)]]

Identifier `01 01 01 01 01 01` is shared between many operators.  Using Block 2, the difference can be mostly detected:

Block 2 content                    | System
---------------------------------- | ---------------------------------
`00000000000000000000000000000000` | [[Transit Access Pass]], [[Breeze]]
`3f332211c0ccddee3f33221101fe01fe` | [[Go-To (Minneapolis)]]

[[Breeze]] MFC cards are no longer issued or valid for travel.

## Serial number ##

The card serial number is 16 digits, typically printed in groups of 4 digits.

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------------------------------------
1     | 3    | 3      | Always `0160`
4     | 15   | 12     | Mifare UID, printed as 32-bit little-endian integer
16    | 16   | 1      | [Luhn check digit](https://en.wikipedia.org/wiki/Luhn_algorithm).

## Balance (`NextfareBalanceRecord`) ##

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
1     | 1    | 1      | Balance is negative (in debt) if bit `0x80` is set
2     | 3    | 2      | Balance in cents
5     | 6    | 2      | ?? gets cleared when travel pass added, gets set when travel pass in use
7     | 7    | 1      | `0xff` pass unused, `0x00` pass used
8     | 8    | 1      | `0xff` pass used, `0x00` pass unused
13    | 13   | 1      | Balance sequence number. The higher of multiple balance records has precedence.
14    | 15   | 2      | Checksum

## Configuration (`NextfareConfigRecord`) ##

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
4     | 8    | 27 bits | Expiry timestamp (see below)
8     | 10   | 2      | Ticket type??

## Top-up (`NextfareTopupRecord`) ##

First | Last | Length  | Field description
-----:|-----:|--------:|------------------------------------
0     | 0    | 1       | Record type (`0x31` for automatic top-ups)
2     | 5    | 27 bits | Timestamp (see below)
6     | 8    | 31 bits | Credit amount, in cents. Drop highest bit (`& 0x7FFF`).
12    | 13   | 2       | Terminal ID
14    | 15   | 2       | Checksum

## Travel pass (`NextfareTravelPassRecord`) ##

First | Last | Length  | Field description
-----:|-----:|--------:|------------------------------------
0     | 0    | 1       | Record type (`0x31` for automatic top-ups)
2     | 5    | 27 bits | Expiry timestamp (see below)
12    | 13   | 2       | Terminal ID
14    | 15   | 2       | Checksum

## Transaction record (`NextfareTransactionRecord`) ##

First | Last | Length  | Field description
-----:|-----:|--------:|------------------------------------
0     | 0    | 1       | Tap type (see below)
1     | 1    | 1       | Vehicle type / Agency ID (varies based on system)
2     | 5    | 27 bits | Timestamp (see below)
5     | 5    | 1 bit   | Transfer / Continuation (bit 5/`0x10` only)
5     | 6    | 11 bits | Journey ID. Lower 5 bits of byte 5 are another field
7     | 9    | 2       | Cost. If (value > 0x8000), then this is a "debit", otherwise it is a credit.
12    | 13   | 2       | Station ID
14    | 15   | 2       | Checksum

For a transit provider that has "tap on" and "tap off", the "tap on" typically debits the default / maximum fare, then the "tap off" will adjust for the difference in cost between that fare and the actual fare.

So if a provider has a default fare of 500 cents, but the actual fare is 300 cents, then there will be:

* A tap record debiting for 500 cents
* A tap record crediting for 200 cents

### Transaction types ###

* `0x05`: Travel pass trips (LAX)
* `0x31`: Stored value trips (SEQ, LAX)
* `0x41`: Travel pass sale (LAX)
* `0x71`, `0x79`: Stored value top-up (SEQ, LAX)

### Timestamps ###

Timestamps are built as follows, in bits (shown byte-reversed):

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
0     | 4    | 5      | Not used for timestamps, belongs to adjacent field
5     | 15   | 11     | Minutes since midnight
16    | 22   | 7      | Number of years since 2000
23    | 26   | 4      | Month, 1 is January
27    | 31   | 5      | Day of month, 1 is the first day of the month

All timestamps are local time of the operator.