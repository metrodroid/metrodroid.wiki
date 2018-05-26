**CharlieCard** is a MIFARE Classic based public transit ticketing system used by MBTA-associated agencies in Boston, MA.

**Note:** This card is not supported by Metrodroid. This contains some initial research notes.

## Serial number

Serial number is printed on the card, in the form: `X-YYYYYYYYYY`.

The `YYYYYYYYYY` section is the MIFARE UID, in little endian.

## Identifying magic

These sections are the same on every card:

* Sector 0, Block 1: `4E 0F 04 10 04 10 04 10 04 10 04 10 04 10 04 10`
* Sector 1, Block 0: `04 10 23 45 66 77 00 00 00 00 00 00 00 00 00 00`

## Keys

All CharlieCards appear to use the same keys.  All the keys that are used appear in some "well known key lists".

Newer CharlieCards are resisted to Nested and Darkside attacks.
