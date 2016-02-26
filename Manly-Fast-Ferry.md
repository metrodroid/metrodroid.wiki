![Manly Fast Ferry smartcard image](https://raw.githubusercontent.com/micolous/metrodroid/master/src/main/res/drawable-hdpi/manly_fast_ferry_card.png)

Manly Fast Ferry has a smart-card ticketing system in use in Sydney, Australia.  It is a private operator ferry ticket (different to [[Opal]]).

The system was developed by ERG (the same ERG who made the defunct T-card system in Sydney), now part of [Vix Technology](https://en.wikipedia.org/wiki/Vix_Technology).  Early cards [had an ERG logo on the reverse side](http://www.robx1.net/nswtkt/private/manlyff/manlyff.htm).  It is probable that other networks also use this data format.

Farebot M will implement this in v2.9.22 (not finished yet).

## Card versions ##

_Some cards are Mifare Plus in Classic 1K emulation mode._  These are resistant to some Mifare Classic cracking tools (mfoc).  Older cards (Mifare Classic) are trivial to crack.

Generation | Year      | Tech      | Description
----------:|-----------|-----------|-------------
1.0        | ~2009     | Classic   | Cards have white border on logo side, "ERG" logo on reverse side, serial in Arial font
2.0        | 2009 - 2014 | Classic | No border on logo side, no ERG logo, serial in Arial font
2.1        | ~2012     | Plus      | Identical to generation 2.0 cards, probably used in a short production run
3.0        | 2015 - present | Plus | Same as generation 2.0 cards, except with serial printed in a dot-matrix type font

## Data format ##

All cards have the first sector as open, which allows viewing of the Preamble and Metadata records.  The balance and transaction information is only available inside the protected area of the card, and requires encryption keys.

The key for each card is unique, but all protected sectors (1 - 15) on a single card have the same key.

The system was formerly used with credits based on a number of trips.  Since it's introduction, the fare structure has changed to a simple stored value card.  Fares vary based on time of day, and can be used to buy items from the on-board café.

Because of this, it is not possible to know which purchases were a fare, and which were at the café.  Farebot M only supports the stored value transactions.

There is no online system for accessing the transaction record on the card.  Information is available at the wharfs and on the ferries.

The card is divided into 16 byte records.  These are stored on blocks 1 and 2 of each sector, and also block 0 for sectors after the 0th.

All values are big endian.  Byte ranges and bit ranges are shown inclusively of the start and end byte/bit.

It appears all cards have the agency 0x0227.

## Record format ##

Byte 0: Major record type:

* 0x01: Balance record class
* 0x02: Regular record class
* 0x32: Preamble record class

## Balance record ##

* Byte 1: 0x00 or 0x01
* Byte 2: Transaction number, never 0x00
* Byte 3-4: unknown
* Byte 5-6: Agency ID (always 0x0227)
* Byte 7-10: unknown, null
* Byte 11-14: Balance, in cents
* Byte 15: unknown

Note: there is a record similar to the balance record that starts with 0x01 0x00 0x00 -- the meaning of this record type is not known

## Regular record ##

* Byte 1: 0x02: Purse record, 0x03: Metadata record
* Byte 2-3: Agency ID (always 0x0227)

### Purse record ###

* Byte 3: 0x08: Credit, 0x09: Debit
* Bit 32-51: Days after card epoch of transaction
* Bit 52-63: Minutes after midnight of transaction
* Byte 8-11: Transaction value
* Byte 12-15: unknown

### Metadata record ###

* Byte 5-6: Card epoch, in number of days since 2000-01-01
* Byte 7-11: Card serial number (printed on card in hex)
* Byte 12-15: unknown

## Preamble record ##

* Byte 0-3: Signature: `32 32 00 00 00 01 01`
* Byte 4-9: unknown
* Byte 10-13: Card serial number (printed on card in hex)
* Byte 14-15: unknown

Note: Some old cards have no serial number printed in the preamble record.  These can be identified when bytes 10-12 are 0x00 (byte 13 is not used and sometimes not 0x00)