![Podorozhnik card image](https://github.com/micolous/metrodroid/raw/master/src/main/res/drawable-hdpi/podorozhnik_card.jpeg)

**Podorozhnik (Подоро́жник)** is the ticketing system used in Saint Petersburg, Russia.  It uses MIFARE Classic 4K cards, and some cards also act as [[Troika]].

Support for this card is added in Metrodroid 2.9.35 (not yet released).

These cards store data in sector 4, which has a fixed key common to every card.  You will need to [[acquire this key|Cracking keys]] and install it into Metrodroid.  Metrodroid identifies these cards by the key.

All numbers on the card are stored as little-endian. Record lengths are shown in bytes, inclusive of the first and last bytes, unless otherwise specified.

## Block layout

Sector | Block | Content
-------|-------|--------
4      | 0     | ??
4      | 1     | Balance data
4      | 2     | ???
8      | 0-2   | [[Troika]] (hybrid cards)

### Balance data (sector 4, block 1)

First | Last | Length | Field description
------|------|--------|------------------------
0     | 3    | 4      | Card balance, in kopeyka (0.01 RUB)
