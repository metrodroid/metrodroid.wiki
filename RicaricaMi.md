RicaricaMi is a card used in Milan. It's MFC and En1545-based

# Sectors/Blocks

Sector.Block | Meaning
-------------|---------
0.0          | Manufacturing block
0.1-0.2      | MAD-like structure with AID=0x0221
1.0-1.2      | General metadata
2.0-5.2      | Contract counters
6.0-9.2      | Contracts
10.0-14.1    | Event log
14.2-15.2    | Unknown

# General metadata

## Block 1.0

Length (bits) | Meaning
--------------|---------
9             | Unknown
32            | Birthdate in BCD date
47            | Unknown
14            | Expiry date (in days since 1.1.1997)
26            | Unknown

## Block 1.1

Length (bits) | Meaning
--------------|---------
64            | Unknown
14            | Issue date
50            | Unknown

## Block 1.2

Unknown

# Subscription counters

Alternating value blocks. Third block is not fully known. Block 2.2 contains serial

# Subscriptions

Alternating blocks. Third block unknown but looks like some kind of flags

Alternating block format:

Length (bits) | Meaning
--------------|---------
6             | Number of validations in a day
14            | Last use date
10            | Unknown
16            | Tariff (contract type)
14            | Start date
14            | End date
52            | Unknown

# Event log

Each event is 2 blocks

Length (bits) | Meaning
--------------|---------
14            | Date
10            | Time
32            | Unknown
2             | Transaction type
5             | Unknown
12            | Location ID
2             | Unknown
10            | Route number
13            | Unknown
13            | Vehicle ID
4             | Transport type
20            | Unknown
5             | Contract pointer
16            | Unknown
10            | First stamp time
12            | First LocationID
3             | Unknown
4             | Transaction counter
67            | Unknown


