**CEPAS** (SS 518) is the interoperable standard for transport ticketing used in Singapore.  Examples of cards that implement it are [[EZ-Link]] and [[NETS Flashpay]].

These are ISO 14443 "Type B" cards, which are less common.  They talk a superset of ISO 7816-4, but don't implement ISO 7816-4 AID selection properly. Metrodroid tries to talk CEPAS to all `IsoDep` cards before switching to AID selection.

Singapore Standard (SS) 418 documents the communications protocol.

Support for these cards was inherited from FareBot, but has since been extended.

Because these cards are Type B, some devices don't communicate with them properly.

[There are also protocol implementation bugs](https://github.com/micolous/metrodroid/issues/366#issuecomment-489089666) in **many Singapore cards** which causes Android devices to not detect them correctly.  This particularly impacts [[NETS Flashpay]], but also impacts _some_ [[EZ-Link]] cards.