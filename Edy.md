**Edy** is a stored value payment system used in Japan. It uses [[FeliCa]] card media.

Metrodroid inherited its Edy support from Farebot; we don't have any actual samples.

Structures listed here are big endian unless otherwise specified.

## System 0xfe00

This is also the "FeliCa Networks Common Area", so will also appear on [[IC (Suica, etc.)|IC (Japan)]] cards.

### Service 0x110b (Identity)

Block | First | Last | Length | Field description
------|-------|------|--------|-------------------
0     | 2     | 9    | 8      | Card ID, as binary-coded decimal

### Service 0x1317 (Balance)

Block | First | Last | Length | Field description
------|-------|------|--------|-------------------
0     | 0     | 2    | 3      | Balance in JPY _(little-endian)_

### Service 0x170f (History)

Each block consists of:

First | Last | Length | Field description
------|------|--------|-------------------
0     | 0    | 1      | Transaction type (see below)
1     | 3    | 3      | Sequence number
4     | 7    | 4      | Timestamp (see below)
8     | 11   | 4      | Value in JPY
12    | 15   | 4      | Balance in JPY

#### Transaction types

* `0x02`: Charge (debit?)
* `0x04`: Gift
* `0x20`: Payment (credit?)

#### Timestamps

Offsets/lengths are specified in bits:

First | Last | Length | Field description
------|------|--------|-------------------
0     | 14   | 15     | Days since 2000-01-01
15    | 31   | 17     | Seconds since 00:00:00 (midnight)
