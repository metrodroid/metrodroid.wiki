**Calypso** is a standard for parking and public transport ticketing, used in a number of European cities.  Support for this card format is in development in Metrodroid.

It consists of two parts (which matter to Metrodroid):

- a protocol built on top of ISO 14443B and ISO 7816, which defines the interface between the card memory.
- a way to leverage ISO 7816 files/records in order to build a parking and public transit ticketing system.

At present, Metrodroid only supports reading the raw data from the cards (in the development branch).  It does not yet support interpreting the contents of these cards.

Prior art:

- https://github.com/L1L1/cardpeek/tree/master/dot_cardpeek_dir/scripts/calypso
- https://github.com/nfc-tools/libnfc/blob/master/examples/pn53x-tamashell-scripts/ReadMobib.sh