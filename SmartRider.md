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
1      | 0-2   | Card configuration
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

## Configuration (Sector 1)
First | Last | Length | Field Description
-----:|-----:|-------:|------------------------------------
5     | 6    | 2      | Initial Token
14    | 15   | 2      | Card Purchase Cost (in cents)
16    | 17   | 2      | Initial Token Issue Date ("Valid From") (days since Jan 1, 1997)
18    | 19   | 2      | Current Token Expiry Date ("Valid To") (days since Jan 1, 1997)
20    | 21   | 2      | Auto-Load reload threshold (in cents)
22    | 23   | 2      | Auto-Load reload value (in cents)
24    | 24   | 2      | Current Token

### Token
SmartRider cards are issued with a token. This token determines the concession, and can be changed at a later date. Non-Standard tokens will revert to Standard automatically if current date exceeds the "Valid To" date.

Token | Name | Fare Type |Description
------:|---------------------|-------|------------------------------------
0x0000 | Pre Issue           | N/A | Cards sold at a RSO or InfoCentre initially have a pre-issue token before being sold
0x0001 | Standard            | Standard Fare | Default token for a SmartRider card
0x0002 | Student To Year12   | Student Fare on weekdays during the school term, Concession Fare otherwise | Issued by MonitorWA to primary and secondary school students
0x0004 | Student Tertiary    | Concession Fare | Issued to full-time students attending a WA university or recognised tertiary institution
0x0006 | Seniors             | Concession Fare with Free off-peak travel | Issued by WA Seniors Card Centre
0x0007 | Health Care         | Concession Fare | Issued by RSO or InfoCentre to eligible Centrelink HCC/PCC holders
0x000e | PTA Free Pass       | Free Travel | Issued to Public Transport Authority staff
0x000f | Pensioner           | Concession Fare with Free off-peak travel | Issued by RSO or InfoCentre to eligible Centrelink HCC/PCC holders
0x0010 | Convention Pass     | Free Travel | Issued by PTA for special events
?      | PTA Concession      | Concession Fare | Issued to spouse of eligible Public Transport Authority staff and retired staff
?      | Veterans Free Pass  | Free Travel | Issued by Elizabeth Quay InfoCentre to eligible Veterans
?      | Veterans Concession | Concession Fare with Free off-peak travel | Issued by Elizabeth Quay InfoCentre to eligible Veterans



## Latest transactions (Sector 2/3 alternating with each transaction)

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
2     | 2    | 1      | Bitfield (see below)
3     | 4    | 2      | Transaction no.
5     | 18   | 14     | Initial Boarding Tag on record
19    | 32   | 14     | Recent Transfer Tag on record
33    | 34   | 2      | Total fare paid (in cents)
35    | 36   | 2      | Default fare for current trip (in cents)
37    | 38   | 2      | Remaining chargeable fare. (in cents)
39    | 40   | 2      | Balance (in cents)
41    | 42   | 2      | Date (days since Jan 1, 1994)
43    | 44   | 2      | Journey no. (incremented from 0, reset when the month changes)
45    | 45   | 1      | Zones Entered Bitfield (updated upon Tag off) (Each bit represents a zone, bit0 = Zone 1, bit1 = Zone 2, etc)

### Latest transaction bitfield

Bit    | If high               | If low
------:|-----------------------|---------------------
`0x01` | Train                 | Bus
`0x02` | Ferry                 | N/A
`0x04` | Synthetic Transaction | Normal Transaction
`0x08` | Transfer              | Initial Trip
`0x10` | Tag on                | Tag off
`0x40` | AutoLoad Discount     | Regular Discount
`0x80` | Balance is Negative   | Balance is Positive

### Tag on Record
First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
0     | 3    | 4      | Timestamp, stored in seconds since 2000-01-01 00:00
4     | 7    | 4      | Vehicle number (not to be confused with route number)
8     | 9    | 2      | Bitfield
10    | 11   | 2      | Route stop (see below)
12    | 12   | 1      | Zone
13    | 13   | 1      | Unknown, related to rail line

#### Tag on Record Route Stop
For buses and ferries this is the index of the stop along the route, where the first stop would be 0, the second 1, and so on. Not to be confused with the real-world stop number.

For trains this represents the station, refer to the below chart.

Station Code | Station Name
-------------|-------------
`2776` | Perth
`2777` | McIver
`2778` | Claisebrook
`3009` | ElizabethQuay
`2779` | Stadium
`2780` | Burswood
`2781` | VictoriaPark
`2782` | Carlisle
`2783` | OatsStreet
`2785` | Welshpool
`2786` | QueensPark
`2787` | Cannington
`2788` | Beckenham
`2603` | Thornlie
`2789` | Kenwick
`2790` | Maddington
`2791` | Gosnells
`2792` | Seaforth
`2793` | Kelmscott
`2794` | Challis
`2795` | Sherwood
`2796` | Armadale
`2775` | CityWest
`2774` | WestLeederville
`2764` | Subiaco
`2759` | Daglish
`2760` | ShentonPark
`2761` | Karrakatta
`2762` | LochStreet
`2765` | Showgrounds
`2766` | Claremont
`2767` | Swanbourne
`2768` | GrantStreet
`2769` | Cottesloe
`2770` | MosmanPark
`2771` | VictoriaStreet
`2772` | NorthFremantle
`2773` | Fremantle
`2803` | Leederville
`2802` | Glendalough
`2801` | Stirling
`2800` | Warwick
`1448` | Greenwood
`2763` | Whitfords
`2799` | Edgewater
`2798` | Joondalup
`2797` | Currambine
`1450` | Clarkson
`1452` | Butler
`3018` | CanningBridge
`3027` | BullCreek
`3036` | Murdoch
`3045` | CockburnCentral
`3050` | AubinGrove
`3054` | Kwinana
`3063` | Wellard
`3072` | Rockingham
`3081` | Warnbro
`3090` | Mandurah
`2804` | EastPerth
`2805` | MountLawley
`2806` | Mayland
`2807` | Meltham
`2808` | Bayswater
`2809` | Ashfield
`2810` | Bassendean
`2811` | SuccessHill
`2812` | Guildford
`2813` | EastGuildford
`2814` | Woodbridge
`2815` | Midland
`5001` | Redcliffe
`5011` | Airport Central
`5021` | High Wycombe

## Transaction records

First | Last | Length | Field description
-----:|-----:|-------:|------------------------------------
3     | 6    | 4      | Timestamp, stored in seconds since 2000-01-01 00:00
7     | 7    | 1      | Bitfield (described below)
8     | 11   | 4      | Route number, stored as ASCII. Route numbers less than 4 characters are stuffed with NULLs
13    | 14   | 2      | Trip cost (in cents)

### Transaction bitfield

Bit    | If high               | If low
------:|-----------------------|---------------------
`0x01` | Train                 | Bus
`0x02` | Ferry                 | N/A
`0x04` | Synthetic Transaction | Normal Transaction
`0x08` | Transfer              | Initial Trip
`0x10` | Tag on                | Tag off

`0x01` and `0x08` are sometimes set on SmartRider cards, but not MyWay.