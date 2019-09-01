**Thales** is a developer of fare collection systems.

There are many generations of systems in place:

* a MIFARE Classic based system, used in [[OV-chipkaart]] (Netherlands) and [[Gautrain]] (South Africa)

  Some newer cards have been replaced with hardened MIFARE Classic cards, or [[fully-locked MIFARE Plus|unsupportable cards]] cards.

* a MIFARE DESFire based system, used in [[AT HOP]] (Auckland, NZ) and [[Nol]] (Dubai, UAE)

**Note:** Thales acquired [[Gemalto]], who have built their own systems as well.

## Thales MFD

Thales MFD cards have two applications: `0xffffff`, and an agency-specific application.

All values are big-endian, and offsets are specified in **bits**, unless otherwise specified.

### Application 0xffffff

> **Note:** Application `0xffffff` [[is also used by other cards|DESFire Application IDs]].

#### File 0x8

Standard file, 64 bytes, freely readable.

First | Last | Length | Description
----- | ---- | ------ | -----------------
61    | 92   | 32     | Card serial number (formatting differs per agency)

## Possible deployments to investigate

* [Cairo Metro, Egypt](https://www.thalesgroup.com/en/worldwide/transportation/press-release/thales-wins-two-new-fare-collection-contracts-cairo-metro)
* [New Delhi and Gurgaon metros, India](https://www.thalesgroup.com/en/worldwide/transportation/press-release/thales-selected-extend-ticketing-system-delhi-metro)
