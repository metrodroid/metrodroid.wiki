![CharlieCard image](https://github.com/micolous/metrodroid/raw/master/src/main/res/drawable-hdpi/charlie_card.jpeg)

**CharlieCard** is a MIFARE Classic based public transit ticketing system used by MBTA-associated agencies in Boston, MA.

## Serial number

Serial number is printed on the card, in the form: `5-YYYYYYYYYY`.

The `YYYYYYYYYY` section is the MIFARE UID, in big endian.

Secondary serial number (printed in small) is of form `LZZZZZZZZZZ` where `ZZZZZZZZZZ` is stored in sector 8 bytes 0-3, big endian

## Block layout

Warning: pure speculation

Sector | Block | Contents             |
-------|-------|----------------------|
0      | 0     | Manufacturer data    |
0      | 1     | Magic                |
0      | 2     | Zero-filled          |
1      | 0     | Magic                |
1      | 1     | Unknown. Mostly zero |
1      | 2     | Unknown. Mostly zero |
2-3    | 0-2   | Balance |
4-5    | 0-2   | Unknown. Mostly zero. Doesn't seem to change |
6-7    | 0-2   | Transaction log      |
8      | 0     | Secondary serial     |
8      | 1-2   | ff-filled            |
9-15   | 0-2   | ff-filled            |

## Identifying magic

These sections are the same on every card:

* Sector 0, Block 1: `4E 0F 04 10 04 10 04 10 04 10 04 10 04 10 04 10`
* Sector 1, Block 0: `04 10 23 45 66 77 00 00 00 00 00 00 00 00 00 00`

## Balance sector

Out of sectors 2 and a newer one needs to be chosen based on transaction counter or timestamp
Block 0, in bits:

Start | End | Len | Meaning                      |
------|-----|-----|------------------------------|
0     | 7   | 8   | Const 0x11                   |
8     | 31  | 24  | Last timestamp. Apparently not updated on initial topup, maybe not updated at topups at all      |
32    | 47  | 16  | ????                         |
48    | 71  | 24  | Validity start timestamp     |
72    | 80  | 9   | ????                         |
81    | 96  | 16  | Transaction counter          |
97    | 111 | 15  | ????                         |
112   | 127 | 16  | Checksum                     |

Block 1, in bits:

Start | End | Len | Meaning                      |
------|-----|-----|------------------------------|
0     | 23  | 24  | Some date?                   |
24    | 39  | 16  | ????                         |
40    | 54  | 15  | Blance, in cents             |
55    | 71  | 57  | ????                         |
112   | 127 | 16  | Checksum                     |

Block 2:

Start | End | Len | Meaning                      |
------|-----|-----|------------------------------|
0     | 111 | 112 | ????                         |
112   | 127 | 16  | Checksum                     |


## Transaction log block

In bits:

Start | End | Len | Meaning                      |
------|-----|-----|------------------------------|
0     | 55  | 56  | Log entry 1                  |
56    | 111 | 56  | Log entry 2                  |
112   | 127 | 16  | Checksum                     |

Log entry layout:

Start | End | Len | Meaning               |
------|-----|-----|-----------------------|
0     | 23  | 24  | Timestamp             |
24    | 36  | 13  | Location              |
37    | 39  | 3   | Transaction type      |
40    | 54  | 15  | Fare, in cents        |
55    | 55  | 1   | ???                   |


## Sector 8, block 0

Start | End | Len | Meaning                      |
------|-----|-----|------------------------------|
0     | 31  | 32  | Secondary serial, big-endian |
32    | 127 | 96  | ff-filled                    |

This is absent on some cards

## Keys

All CharlieCards appear to use the same keys.  All the keys that are used appear in some "well known key lists".

Newer CharlieCards are resistant to Nested and Darkside attacks.
