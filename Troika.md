![(Troika card image)](https://github.com/micolous/metrodroid/raw/master/src/main/res/drawable-hdpi/troika_card.jpeg)

**Troika (Тройка)** is the ticketing system used in Moscow, Russia. It uses MIFARE Classic 4K cards, and some cards also act as [[Podorozhnik]].

Support for this card is added in Metrodroid 2.9.35 (not yet released).

These cards store data in sectors 7 and 8, which has a fixed key common to every card.  You will need to [[acquire this key|Cracking keys]] and install it into Metrodroid.  Metrodroid identifies these cards by the key.

All numbers on the card are stored as big-endian. Record lengths are shown in bits, inclusive of the first and last bits, unless otherwise specified.

## Block layout

Sector | Block | Content
-------|-------|--------
4      | 0-2   | [[Podorozhnik]] (hybrid cards)
5      | 0-2   | [[Podorozhnik]] (hybrid cards)
7      | 0     | Metadata (multi-ride)
7      | 1     | Balance (multi-ride)
7      | 2     | Balance (copy of block 1)
7      | 3     | Magic (constant)
8      | 0     | Metadata (e-purse)
8      | 1     | Balance (e-purse)
8      | 2     | Balance (copy of block 1)
8      | 3     | Magic (constant)

### Metadata, e-purse (sector 8, block 0)

First | Last | Length | Field description
------|------|--------|------------------------
0     | 19   | 20     | Some kind of magic identifier
20    | 51   | 32     | Serial number
52    | 63   | 12     | ???
64    | 79   | 15     | Expiry date of purse, not of ticket, in days since 1992-01-01
80    | 88   | 9     | ???
89    | 96   | 8      | Original number of rides + 1
97    | 112  | 16     | Validity start date of ticket, in days since 1992-01-01
113   | 127  | 15     | ???

### Balance data, multi-ride (sector 7, block 1 and 2)

First | Last | Length | Field description
------|------|--------|-----------------------
0     | 22   | 23     | Validity length in minutes
23    | 39   | 17     | ???
40    | 48   | 9      | Number of remaining trips
49    | 65   | 16     | Last validator
66    | 71   | 6      | ???
72    | 87   | 16     | Last trip timestamp. In minutes before validity end.
88    | 95   | 8      | ???
96    | 127  | 32     | Some kind of checksum

block 2 is verbatim copy of block 1

### Magic (sector 7, block 3)
Block 3 is the same constant on all available dumps

### Metadata, e-purse (sector 8, block 0)

First | Last | Length | Field description
------|------|--------|------------------------
0     | 19   | 20     | Constant, probably magic number
20    | 51   | 32     | Serial number
52    | 60   | 9      | Constant on all available dumps. Supposedly card type (normal or concession)
61    | 76   | 16     | Expiry date, in days since 1992-01-01
77    | 87   | 11     | Constant on all available dumps. Supposedly card type (normal or concession)
88    | 127  | 40     | Zero on all available dumps

### Balance data, e-purse (sector 8, block 1 and 2)

First | Last | Length | Field description
------|------|--------|-----------------------
0     | 15   | 16     | Last validator
16    | 38   | 23     | Last validation timestamp, in minutes after 1.1.2016
39    | 49   | 11     | Last transfer timestamp, in minutes after last validation
50    | 59   | 10     | Apparently transport type (0x140=metro) but more dumps are needed
60    | 81   | 22     | Card balance, in kopeyka (0.01 RUB)
82    | 83   | 2      | Applicable rate (Edinyj or 90 minutes)
84    | 95   | 12     | Zero on all available dumps
96    | 127  | 32     | Some kind of checksum
block 2 is verbatim copy of block 1

### Magic (sector 8, block 3)
Block 3 is the same constant on all available dumps
