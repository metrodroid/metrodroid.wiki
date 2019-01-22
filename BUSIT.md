**BUSIT** is the public transit smart card used in Hamilton and Waikato, New Zealand.

## Keying

The card technology is MIFARE Classic 1K (likely Fudan Microelectronics FM11RF08). All sectors use a default Key A and B (`FF FF FF FF FF FF`).

## Sector Layout

Sector | Block | Content
-------|-------|--------
0      | 0     | MIFARE UID and manufacturer information
0      | 1     | Preamble: card magic?
0      | 2     | Empty (`00`)
1      | 0     | Metadata: card number
1      | 1     | Unknown
1      | 2     | Empty (`FF`)
2      | 0     | Unknown
2      | 1     | Balance
2      | 2     | Empty (`FF`)

## Records

All data on the card is little endian.  Record lengths are shown in bytes, inclusive of the first and last bytes, unless otherwise specified.

### Sector 1 Block 0

First | Last | Length | Field description
------|------|--------|-------------------
4     | 7    | 4      | Card number (binary-coded decimal)

### Sector 2 Block 1

First | Last | Length | Field description
------|------|--------|-------------------
9     | 10   | 2      | Balance (cents)

## References

* [Stephen Shkardoon: Cracking the Waikato bus card system](https://medium.com/@ss23/cracking-the-waikato-bus-card-system-3ccd5dc83a0)
* [BalanceIT](https://github.com/ss23/BusitBalanceViewer/blob/master/app/src/main/java/nz/geek/ss23/balanceit/MainActivity.java) (stand-alone Android application for reading the balance of a BUSIT card)