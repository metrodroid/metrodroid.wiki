SmartRider is the smart-card ticketing system in use in Perth, Australia. It is also used in some major towns in Western Australia.  [[MyWay]] (used in Australian Capital Territory) is based on this card format, with some minor differences.

SmartRider cards are Mifare Classic cards.

Parking fees do not appear to be stored anywhere on the card.

## Block layout

Sector | Block | Content
------ | ----- | --------------------
0      | 1-2   | Card header
2-3    | 0-2   | Latest transactions / balance
4-9    | 0-2   | Empty
10-13  | 0-2   | Transaction records*

* = [[MyWay]] only uses sectors 10-12 for transactions.

## Header (Sector 0)

### Block 1

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
6     | 10   | 5      | Serial number (hex-encoded)

## Latest transactions

### Block 2

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
5     | 6    | 2      | Last fare charged (in cents)
7     | 8    | 2      | Balance (in cents)

## Transaction records

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
3     | 6    | 4      | Timestamp, stored in seconds since 2000-01-01 00:00
7     | 7    | 1      | Tap on: `0x10`, Tap off: `0x00`
8     | 11   | 4      | Route number, stored as ASCII. Route numbers less than 4 characters are stuffed with NULLs
13    | 14   | 2      | Trip cost (in cents)
