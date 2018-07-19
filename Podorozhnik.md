![Podorozhnik card image](https://github.com/micolous/metrodroid/raw/master/src/main/res/drawable-hdpi/podorozhnik_card.jpeg)

**Podorozhnik (Подорожник)** is the ticketing system used in Saint Petersburg, Russia.  It uses MIFARE Classic 4K cards, and some cards also act as [[Troika]].

Support for this card is added in Metrodroid 2.9.35 (not yet released).

These cards store data in sector 4, which has a fixed key common to every card.  You will need to [[acquire this key|Cracking keys]] and install it into Metrodroid.  Metrodroid identifies these cards by the key.

All numbers on the card are stored as little-endian. Record lengths are shown in bytes, inclusive of the first and last bytes, unless otherwise specified.

## Block layout

Sector | Block | Content
-------|-------|--------
4      | 0     | Balance data
4      | 1     | Balance data (copy of block 0)
4      | 2     | Topup data
4      | 3     | Block config
5      | 0     | Validation data
5      | 1     | Transport data
5      | 2     | Transport data (copy of block 1)
5      | 3     | Block config
8      | 0-2   | [[Troika]] (hybrid cards)

### Balance data (sector 4, blocks 0 and 1)

First | Last | Length | Field description
------|------|--------|------------------------
0     | 3    | 4      | Card balance, in kopeyka (0.01 RUB)
4     | 7    | 4      | Binary-not of card balance
8     | 11   | 4      | Card balance (copy)
12    | 15   | 4      | ??? (constant on all available dumps)

block 1 is verbatim copy of block 0

### Topup data (sector 4, blocks 2)
First | Last | Length | Field description
------|------|--------|------------------------
0     | 1    | 2      | ??? (constant on all available dumps)
2     | 4    | 3      | Last topup timestamp, in minutes after 2010-01-01
5     | 7    | 3      | ???
8     | 10   | 3      | Last topup, in kopeyka (0.01 RUB)
11    | 15   | 5      | ???

### Validation data (sector 5, blocks 0)

First | Last | Length | Field description
------|------|--------|------------------------
0     | 2    | 3      | Last spend timestamp, in minutes after 2010-01-01
3     | 3    | 1      | ???
4     | 5    | 2      | Last validator
6     | 9    | 4      | Last spend, in kopeyka (0.01 RUB)
10    | 13   | 4      | Zero on all available dumps
14    | 15   | 2      | ???

### Transport data (sector 5, blocks 1 and 2)

First | Last | Length | Field description
------|------|--------|------------------------
0     | 0    | 1      | Ground trips counter
1     | 1    | 1      | Subway trips counter
2     | 4    | 3      | Last trip timestamp, in minutes after 2010-01-01
5     | 9    | 5      | ???
10    | 15   | 6      | Zero on all available dumps

block 2 is verbatim copy of block 1

