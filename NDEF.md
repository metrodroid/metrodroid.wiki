**NDEF** is an NFC Forum standard for storing data on various types of card media.

There are standards for many kinds of cards:

* ISO 7816-4 on ISO 14443-A (14a/NfcA) and 14443-B (14b/NfcB) card media
* MIFARE Classic
* [[FeliCa]]

This isn't a transit card standard, and Metrodroid doesn't support this format.  However, the Android OS itself will try to read NDEF cards and take action on them (eg: open URL in web browser, launch Android application...)

There may be some transit cards that use NDEF format to store data, or to direct cardholders to a web site.

## ISO7816

In the presence of an `IsoDep` card, Android's NFC driver attempts to probe for NDEF cards before handing off to the application.

There are two AIDs used:

1. `D2760000850101`: NXP NDEF v2.0
2. `D2760000850100`: NXP NDEF v1.0 (also used by DESFire application)

References:

* [libnfc-nci rw_t4t_select_application](https://android.googlesource.com/platform/external/libnfc-nci/+/2afac84d489ff3f3f15c7ae84c03268cd1f38592/src/nfc/tags/rw_t4t.c#371)

TODO

## MIFARE Classic

TODO: See https://www.nxp.com/docs/en/application-note/AN1305.pdf

## FeliCa

**FeliCa** designates the system code `0x4000` to NDEF messages.

**FeliCa Lite** may also operate in an NDEF compatibility mode by setting some memory configuration options (see `MC[3]` in _FeliCa Lite User's Manual_).

