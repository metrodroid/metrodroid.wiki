Zolotaya Korona (Russian: Золотая Корона, translation: Golden Crown) is a system present in many Russian cities. Full list is available from their website: t-karta.ru . They use MFC cards.

# Layout

* Sector 0 is MAD. Key is standard MAD key (a0a1a2a3a4a5)
* Sector 4 is trip and refill data (MAD type 0x18ee). Key is standard MAD key (a0a1a2a3a4a5)
* Sector 6 is the purse (MAD type 0x18ee). Key is static for a given region/card type
* Sector 15 is card information sector (MAD type 0x0005). Key is standard MAD key (a0a1a2a3a4a5)
* All other sectors are empty and unused

# Time

Time is similar to Unix-time but uses local time instead of GMT as base

# Sector 4

## Block 0

This block seems to be BCD-encoded

Start (nibbles) | End (nibbles) | Length (nibbles)  | Description
----------------|---------------|-------------------|------------
0               | 2             |  3                | Const: 109
3               | 14            | 12                | Card serial number without prefix and luhn
15              | 15            |  1                | Type of concessionary fare
16              | 16            |  1                | Const: 0
17              | 19            |  3                | Amount of sold cards
20              | 20            |  1                | Const: 4
21              | 21            |  1                | Unknown
22              | 31            | 10                | Usually 0101010101 but on some cards it's different
27              | 27            |  1                | Money or trips

## Block 1

This is refill block and it's little-endian encoded

Start (bytes) | End (bytes) | Length (bytes)  | Description
--------------|-------------|-----------------|------------
0             | 0           |  1              | Const: 02
1             | 2           |  2              | Refill machine ID
3             | 6           |  4              | Time
7             | 10          |  4              | Amount
11            | 12          |  2              | Refill counter
13            | 15          |  3              | Hash?

## Block 2

This is trip block and it's little-endian encoded

Start (bytes) | End (bytes) | Length (bytes)  | Description
--------------|-------------|-----------------|------------
0             | 1           |  2              | Const: 034a (Possibly 3 = length of Validator ID. Possibly 4a = 'J' from first letter of validator ID)
2             | 4           |  3              | Validator ID in BCD
5             | 5           |  1              | Const: 00 (Possibly part of validator ID)
6             | 9           |  4              | Time
10            | 10          |  1              | Track number (sequential number of bus round-trip)
11            | 14          |  4              | Previous balance in kopeyka
15            | 15          |  1              | Const: 80

# Sector 6

## Blocks 0 and 1

Identical blocks. Value blocks with balance in kopeyka as value

## Block 2

No idea so far

# Sector 15

It contains some kind of tagged structure spanning the entire sector. It looks like e2 and f2 were swapped which leads me to believe that it was manually encoded and a mistake slipped in

* e2. Should have been f2. Type=7. Length=0x12
   *   87808e2087aeabaef2a0ef208aaee0aeada0. Should have been 87808e2087aeabaee2a0ef208aaee0aeada0. It says "ЗАО Золотая Корона" (Zolotaya korona closed-stock company) after correcting mistake
* 000000000000. 6 zeros
* c3. Type = 6. Length = 3
    * Card type. Leading byte is the region code
* c5. Type = 6. Length = 5
    * 0000000000. 5 zeros
* cb. Type = 6. Length = 11
    * BCD-encoded card number
* 00
* Some kind of 1-byte checksum
