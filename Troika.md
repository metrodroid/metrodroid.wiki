![(Troika card image)](https://github.com/micolous/metrodroid/raw/master/src/main/res/drawable-hdpi/troika_card.jpeg)

**Troika (Тройка)** is the ticketing system used in Moscow, Russia. It uses MIFARE Classic 4K cards, and some cards also act as [[Podorozhnik]].

Support for this card is added in Metrodroid 2.9.35 (not yet released).

These cards store data in sector 8, which has a fixed key common to every card.  You will need to [[acquire this key|Cracking keys]] and install it into Metrodroid.  Metrodroid identifies these cards by the key.

All numbers on the card are stored as big-endian. Record lengths are shown in bits, inclusive of the first and last bits, unless otherwise specified.

## Block layout

Sector | Block | Content
-------|-------|--------
4      | 0-2   | [[Podorozhnik]] (hybrid cards)
8      | 0     | Metadata
8      | 1     | Balance

### Metadata (sector 8, block 0)

First | Last | Length | Field description
------|------|--------|------------------------
20    | 51   | 32     | Serial number
61    | 76   | 16     | Expiry date, in days since 1992-02-02

### Balance data (sector 8, block 1)

First | Last | Length | Field description
------|------|--------|------------------------
60    | 81   | 22     | Card balance, in kopeyka (0.01 RUB)
