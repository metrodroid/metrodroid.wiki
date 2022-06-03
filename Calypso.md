**Calypso** is a standard for parking and public transport ticketing, managed by the [Calypso Networks Association](https://calypsonet.org/). There are many vendors who supply compatible cards and equipment. It is used by multiple agencies around the world, mostly in western Europe:

!["Calypso around the world"](https://user-images.githubusercontent.com/246847/171804982-00164f0c-d15d-41bd-bcdd-346c377b8acd.png)

**Image:** "Calypso around the world", from [CALYPSO Handbook](http://www.calypsonet-asso.org/downloads/100324-CalypsoHandbook-11.pdf), ©2010 Calypso Networks Association

----

The specification consists of two parts (which matter to Metrodroid):

- a protocol built on top of ISO 14443B and ISO 7816, which defines the interface between the card memory.
- a way to leverage ISO 7816 files/records in order to build a parking and public transit ticketing system.

The EN1545 standard is a closely related data format, used by both Calypso and non-Calypso cards.

There are multiple Calypso cards supported by Metrodroid:

* Carta Mobile (Pisa, Italy)
* Intercode (multiple French cards)
* Mobib (Brussels, Belgium)
* OPUS (Québec, Canada)
* Rav Kav (Israel)
* Venezia Unica (Venice, Italy)
* Viva (Lisbon, Portugal)

In Metrodroid:

* Card interface code: [CalypsoApplication](https://github.com/metrodroid/metrodroid/blob/master/src/commonMain/kotlin/au/id/micolous/metrodroid/card/calypso/CalypsoApplication.kt).

Prior art:

- https://github.com/L1L1/cardpeek/tree/master/dot_cardpeek_dir/scripts/calypso
- https://github.com/nfc-tools/libnfc/blob/master/examples/pn53x-tamashell-scripts/ReadMobib.sh