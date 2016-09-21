![Go card image](https://raw.githubusercontent.com/micolous/metrodroid/master/src/main/res/drawable-hdpi/seqgo_card.png)

Go card is the smart-card ticketing system in use in South-East Queensland (Brisbane), Australia. The system is designed by Cubic (Nextfare), and it is used on Translink services.

Basic support for this card was added in Farebot M v2.9.24.

Go cards are Mifare Classic 1K cards, with newer cards being Mifare Plus in MFC emulation mode.

There are [[no freely readable sectors on this card|MFC Fully Locked Card]].  Every card has a _different_ set of keys, and these are different for each sector.

Field values are shown in bytes, and little endian unless otherwise specified. Ranges are shown inclusive of the first and last bit or byte.

Python script which decodes some values (old): https://gist.github.com/micolous/5884e82a5ea7aff6c1df

## Card series ##

The card series is printed on the back of the card at the top, to the left of the card number.  This has two letters and two 2 digit numbers.  The letters indicate the card's model, and the first pair digits are the year of issue (plus 2000).

Series | Offline crackable  | Card model
------ | ------------------ | --------------------
AK     | :no_entry_sign:    | Mifare Plus in MFC emulation mode (card number printed in grey)
GD     | :white_check_mark: | Mifare Classic 1K (card number printed in black)

There are also **Go Access**, **Go Explore** and **SEEQ** variants of Go card.  These have travel passes which give unlimited travel for a number of days.  The format of those cards is not yet known, as no samples have been acquired.


## Sector 0 / Block 0 ##

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------------------------------------
0     | 3    | 4      | Serial number of card (digits 4-15) (this is also the card's UID)

Digits 1-3 are always `016`.  Digit 16 is a [Luhn check digit](https://en.wikipedia.org/wiki/Luhn_algorithm).


## Sector 0 / Block 1 ##

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
1     | 8    | 8      | Magic: `16 18 1A 1B 1C 1D 1E 1F`
9     | 15   | 6      | Magic: `5A 5B 20 21 22 23` or `20 21 22 23 01 01` on old cards

## Other blocks ##

Other blocks have a different types (specified in byte 0 of each block):

* `0x01`: Meta record type
* `0x31`: Standard record type

The last two bytes of each record is a checksum.

### Meta record type ###

Byte 1 specifies the subtype of meta record:

* `0x00`: Unknown
* `0x01`: Manual card top-up (using ticket vending machine)
* other: Balance record type

### Standard record type ###

Byte 1 specifies the subtype of standard record:

* `0x01`: Automatic card top-up (using linked credit card)
* other: Tap record

### Balance record type ###

More than one balance record may be one the card, generally at most two.

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
0     | 0    | 1      | Meta record type (always `0x01`)
1     | 1    | 1      | Meta record subtype (never `0x00` or `0x01`)
2     | 3    | 2      | Balance in cents
13    | 13   | 1      | Balance sequence number. The higher of multiple balance records has precedence.
14    | 15   | 2      | Checksum

### Top-up record type ###

First | Last | Length  | Field description
-----:|-----:|--------:|------------------------------------
0     | 0    | 1       | Record type (`0x01` for manual top-ups, `0x31` for automatic top-ups)
1     | 1    | 1       | Record subtype (always `0x01`)
2     | 5    | 27 bits | Timestamp (see below)
6     | 8    | 2       | Credit amount, in cents
12    | 13   | 2       | Terminal ID. This uses different station numbering to tap-on/off events.
14    | 15   | 2       | Checksum

### Tap record type ###

First | Last | Length  | Field description
-----:|-----:|--------:|------------------------------------
0     | 0    | 1       | Record type (always `0x31`)
1     | 1    | 1       | Vehicle type (see below)
2     | 5    | 27 bits | Timestamp (see below)
5     | 5    | 1 bit   | Transfer / Continuation (bit 5/`0x10` only)
5     | 6    | 11 bits | Journey ID. Lower 5 bits of byte 5 are another field
12    | 13   | 2       | Station ID
14    | 15   | 2       | Checksum

### Timestamps ###

Timestamps are built as follows, in bits (shown byte-reversed):

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
0     | 5    | 5      | Not used for timestamps, belongs to adjacent field
5     | 15   | 11     | Minutes since midnight
16    | 22   | 7      | Number of years since 2000
23    | 26   | 4      | Month, 1 is January
27    | 31   | 5      | Day of month, 1 is the first day of the month

### Station IDs ###

Station IDs are unique and do not match published stop IDs.

### Vehicle types ###

* `0x04`: Bus
* `0x05`: Rail
* `0x12`: Ferry