**CEPAS** (SS 518) is the interoperable standard for transport ticketing used in Singapore.  Examples of cards that implement it are [[EZ-Link]] and [[NETS Flashpay]].

These are ISO 14443 Type B cards.  They talk a superset of ISO 7816-4, but don't implement ISO 7816-4 AID selection properly. Metrodroid tries to talk CEPAS to all `IsoDep` cards before switching to AID selection.

Singapore Standard (SS) 418 documents the communications protocol.

Support for these cards was inherited from FareBot, but has since been extended.
