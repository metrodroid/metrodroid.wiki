The **Queensland Driver License** has two smartcard forms:

* First generation: 2010 - 2019 (contact smartcard)
* Second generation: 2019 - (contactless smartcard)

Cards issued prior to 2010 are laminated cards.

This information likely also applies to photo identification cards and marine licenses; but that is not tested.

**These are not supported by any version Metrodroid.**

## First generation

First generation cards were issued ~2010 - 2019-04.  They appear to be a Gemalto card, compatible with Global Platform v2.1.1 and Java Card v2.

The card appears to handle `DF` selection with an incomplete name (`00 a4 0400 00`), but doesn't handle the "next occurrence" bit correctly (`00 a4 0402 00`); it just keeps selecting the same DF.

The card responds to the Gemalto Card Manager AID `a000000018434d00`.

Tag 0x0045 contains the card number that is printed on the _back_ of the card.

At present, information about other AIDs is not known.  Global Platform requires proper keys to get a listing of applications installed on the card; keys appear to _not_ be the default ones.

## Second generation

No samples collected yet...