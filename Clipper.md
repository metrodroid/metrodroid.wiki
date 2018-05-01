![Clipper card image](https://raw.githubusercontent.com/micolous/metrodroid/master/src/main/res/drawable-hdpi/clipper_card.png)

**Clipper** is a MIFARE DESFire based public transit ticketing system in use by multiple agencies in San Francisco (and the greater Bay Area), CA, USA.

The system was originally developed as _TransLink_ by ERG and Motorola (many fareboxes in use bare ERG logos), but since launch is administered by Cubic (value-add machines are of a standard Cubic design, similar to those in [[Los Angeles|Transit Access Pass]] and [[Brisbane|Go (SEQ)]]).

Clipper uses a _different_ card format to other Cubic and ERG systems.

All values on the card are big-endian, and timestamps are stored as seconds since 1900-01-01 00:00:00 UTC.

All data is in application ID `0x9011f2`.

Support for this card was mostly inherited from Farebot.  Compatibility with original _TransLink_ cards is unknown.  Travel passes are not yet supported.

## File `0x1` (Card Metadata)

First | Last | Length | Field description
-----:|-----:|-------:|-------------------------------------------
8     | 9    | 2      | Card expiry date, in days since 1900-01-01

## File `0x2` (Balance)

First | Last | Length | Field description
-----:|-----:|-------:|-------------------------------------------
4     | 7    | 4      | Last use timestamp
18    | 19   | 2      | Card balance (cents)

## File `0x4` (Refills)

Refill records are 32 bytes long.  Each record has the following format:

First | Last | Length | Field description
-----:|-----:|-------:|-------------------------------------------
2     | 3    | 2      | Transit agency
4     | 7    | 4      | Timestamp
8     | 11   | 4      | Machine ID (on receipts, this is shown in hex)
14    | 15   | 2      | Refill amount (in cents)

## File `0x5`

## File `0x6`

## File `0x8`

## File `0xe` (Trips)

Trip records are 32 bytes long.

Each trip contains 1 or 2 records corresponding to it -- one which has only an entry timestamp and station ID, but may also have one with an exit timestamp and station ID.  Only certain transit modes require "tapping off" when exiting a station (eg: Caltrain).

Each record has the following format:

First | Last | Length | Field description
-----:|-----:|-------:|-------------------------------------------
2     | 3    | 2      | Transit agency
6     | 7    | 2      | Fare (in cents)
12    | 15   | 4      | Entry timestamp
16    | 19   | 4      | Exit timestamp (optional)
20    | 21   | 2      | Entry station ID
22    | 23   | 2      | Exit station ID (optional)
28    | 29   | 2      | Route ID

## File `0xf`
