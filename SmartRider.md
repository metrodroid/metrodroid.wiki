**SmartRider** is the smart-card ticketing system in use in Perth, Australia. It is also used in some major towns in Western Australia.  [The system is developed by **Downer EDI and Parkeon**](https://www.mediastatements.wa.gov.au/Pages/Gallop/2003/07/Preferred-tenderer-for-public-transport-smartcard-announced.aspx), and the back-office is referred to as "BOSS".

[[MyWay]] (used in Australian Capital Territory) is based on this card format, with some minor differences.

SmartRider cards are Mifare Classic cards, and encryption keys are required to read the card.

Metrodroid 2.9.31 and later can read this card.  It detects the card format by which keys are in use, which is only possible with scans made by this version and later.

Parking fees do not appear to be stored anywhere on the card.

Values are little-endian unless otherwise stated.

> **Note:** Parkeon _also_ sell standalone ticketing hardware, such as [Astreo (ticket vending machine)](https://www.parkeon.com/our-solutions/product-catalogue/astreo-2/), [Axio (platform ticket validator)](https://www.parkeon.co.uk/our-solutions/product-catalogue/axio-platform-validator/) [Infigo](https://www.parkeon.us/our-solutions/product-catalogue/infigo/)/[Wayfarer (bus driver ticket consoles)](https://www.parkeon.com/unitedkingdom/wp-content/uploads/sites/5/2014/03/Way6-v2.pdf).
>
> These are generally sold as "open architecture" PC-like platforms (running Android, Linux or Windows CE), so are used in many cities, _even where Parkeon is not the provider of the "back office" service._

## Key Diversification

There are three keys that are the same on all SmartRider cards:

* Sector 0 Key A: Standard Key 1
* Sector 6-9 Key A: Standard Key 2
* Sector 6-9 Key B: Standard Key 3

There are other keys used on other sectors of the card, which are unique to each card:

* Sector 1-5, 10-15 Key A: Unique Key 1
* Sector 0-5, 10-15 Key B: Unique Key 2

In order to read useful data from the card, you will need to crack either all Key A or all Key B.

## Block layout

Sector | Block | Content
------ | ----- | --------------------
0      | 1-2   | Card header
2-3    | 0-2   | Latest transactions / balance
4-9    | 0-2   | Empty
10-13  | 0-2   | Transaction records (SmartRider only)
10-12  | 0-2   | Transaction records ([[MyWay]] only)
13     | 0-2   | Empty ([[MyWay]] only)
14     | 0-2   | Unknown
15     | 0     | All `0xff`
15     | 1-2   | Unknown (SmartRider only)
15     | 1-2   | Empty ([[MyWay]] only)

## Header (Sector 0)

### Block 1

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
6     | 10   | 5      | Serial number (hex-encoded)

## Latest transactions

### Block 2

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
5     | 6    | 2      | Last fare charged (in cents) (MyWay only)
7     | 8    | 2      | Balance (in cents)

## Transaction records

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
3     | 6    | 4      | Timestamp, stored in seconds since 2000-01-01 00:00
7     | 7    | 1      | Bitfield (described below)
8     | 11   | 4      | Route number, stored as ASCII. Route numbers less than 4 characters are stuffed with NULLs
13    | 14   | 2      | Trip cost (in cents)

### Transaction bitfield

Bit    | If high       | If low
------:|---------------|---------------------
`0x10` | Tag on        | Tag off

`0x01` and `0x08` are sometimes set on SmartRider cards, but not MyWay.  Meaning unknown.