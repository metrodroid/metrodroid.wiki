**BUSIT** is the public transit smart card used in Hamilton City and the greater Waikato Region, New Zealand.

Metrodroid v2.9.38 adds support for this card.

## Keying

The card technology is MIFARE Classic 1K (likely Fudan Microelectronics FM11RF08). All sectors use a default Key A and B (`FF FF FF FF FF FF`).

Because this is a factory-default key, one does not need additional encryption keys to be able to read this card.

## Sector Layout

Sector | Block | Content
-------|-------|--------
0      | 0     | MIFARE UID and manufacturer information
0      | 1     | Preamble: card magic?
0      | 2     | Empty (`00`)
1-4    | 0-2   | Record group 1 (see below)
5-8    | 0-2   | Record group 2 (see below)
9      | 0-2   | Empty (`00`)
10     | 0     | Empty (`00`)
10     | 1     | Unknown
10     | 2     | Empty (`00`)
11-15  | 0-2   | Empty (`00`)

## Records

All data on the card is little endian.  Record lengths are shown in bytes, inclusive of the first and last bytes, unless otherwise specified.

### Sector 0 Block 1

First | Last | Length | Field description
------|------|--------|-------------------
0     | 4    | 5      | Card magic: `Panda`

## Record groups

There are two record groups on the card with the same structure.

Sector | Block | Content
-------|-------|--------
1/5    | 0     | Preamble / card number
1/5    | 1     | Unknown
1/5    | 2     | Empty (`FF`)
2/6    | 0     | Empty (`FF`)
2/6    | 1     | Balance
2/6    | 2     | Empty (`FF`)
3/7    | 0     | Unknown (but differs between groups)
3/7    | 1     | Empty (`FF`)
3/7    | 2     | Mostly empty (`FF`)
4/8    | 0     | Empty (`FF`)
4/8    | 1     | Unknown (but differs between groups)
4/8    | 2     | Empty (`00`)

### Sector 1/5 Block 0

First | Last | Length | Field description
------|------|--------|-------------------
4     | 7    | 4      | Card number (binary-coded decimal)

### Sector 2/6 Block 1

First | Last | Length | Field description
------|------|--------|-------------------
9     | 10   | 2      | Balance (cents)

### Sector 3/7 Block 0

First | Last | Length | Field description
------|------|--------|-------------------
2     | 5    | 4      | Transaction ID or timestamp??


## References

* [Stephen Shkardoon: Cracking the Waikato bus card system](https://medium.com/@ss23/cracking-the-waikato-bus-card-system-3ccd5dc83a0)
* [BalanceIT](https://github.com/ss23/BusitBalanceViewer/blob/master/app/src/main/java/nz/geek/ss23/balanceit/MainActivity.java) (stand-alone Android application for reading the balance of a BUSIT card)