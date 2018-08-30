**CharlieCard** is a MIFARE Classic based public transit ticketing system used by MBTA-associated agencies in Boston, MA.

**Note:** This card is not supported by Metrodroid. This contains some initial research notes.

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
Block 0:

Start | End | Len | Meaning                      |
------|-----|-----|------------------------------|
0     | 0   | 1   | Const                        |
1     | 3   | 3   | Timestamp                    |
4     | 9   | 6   | ????                         |
10    | 11  | 2   | Transaction counter          |
12    | 13  | 2   | ????                         |
14    | 15  | 2   | Checksum                     |

Block 1:

Start | End | Len | Meaning                      |
------|-----|-----|------------------------------|
0     | 2   | 3   | Expiry date                  |
3     | 4   | 2   | ????                         |
5     | 6   | 2   | Blance, in cents             |
7     | 13  | 7   | ????                         |
14    | 15  | 2   | Checksum                     |

Block 2:

Start | End | Len | Meaning                      |
------|-----|-----|------------------------------|
0     | 13  | 14  | ????                         |
14    | 15  | 2   | Checksum                     |


## Transaction log block

Warning: pure speculation

Start | End | Len | Meaning                      |
------|-----|-----|------------------------------|
0     | 6   | 7   | Log entry 1                  |
7     | 13  | 7   | Log entry 2                  |
14    | 15  | 2   | Checksum                     |

Log entry layout:

Start | End | Len | Meaning               |
------|-----|-----|-----------------------|
0     | 2   | 3   | Timestamp             |
3     | 4   | 2   | Location, low 3 bits = transaction type              |
5     | 6   | 2   | Fare, in cents        |


## Sector 8, block 0

Start | End | Len | Meaning                      |
------|-----|-----|------------------------------|
0     | 3   | 4   | Secondary serial, big-endian |
4     | 15  | 12  | ff-filled                    |

## Keys

All CharlieCards appear to use the same keys.  All the keys that are used appear in some "well known key lists".

Newer CharlieCards are resisted to Nested and Darkside attacks.
