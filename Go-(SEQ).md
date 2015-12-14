Go card is the smart-card ticketing system in use in South-East Queensland (Brisbane), Australia. It is operated by Translink.

Go cards are Mifare Classic 1K cards.

There are no freely readable sectors on this card.  Every card has a _different_ set of keys, and these are different for each sector.  You will need to crack the keys for your card in order to get access to the data within -- this cannot be done with your phone.

Newer cards appear to be resistant to cracking the key.  If your card has a "light rail" (G:link) icon on the lower left corner reverse side (in addition to the "bus", "train" and "citycat" icons), it is probably a newer series.

Field values are shown in bytes, and little endian unless otherwise specified.

This is being worked on in the `gocard` branch.

Python script which decodes some values: https://gist.github.com/micolous/5884e82a5ea7aff6c1df

## Sector 0 / Block 0 ##

Start | End | Length | Field description
-----:|----:|-------:|------------------------------------
0     | 4   | 4      | Serial number of card (digits 4-15)

## Sector 0 / Block 1 ##

Start | End | Length | Field description
-----:|----:|-------:|------------------------------------
1     | 9   | 8      | Magic: `16 18 1A 1B 1C 1D 1E 1F`
