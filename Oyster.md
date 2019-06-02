**Oyster** is a public transit smartcard used in London, UK, administered by Transport for London (TfL).  It is _different_ to the national [[ITSO]] card.

The system was developed by Cubic, but uses a different card format to other Cubic systems.

Oyster has two types of card media:

* an older, Mifare Classic 1K based card.
* a newer, Mifare DESFire based card (rolled out from 2009-12).  These have a "D" printed in the lower left corner of the card.

  The newer DESFire cards have no freely readable sectors, so until there is work on breaking the authentication system on DESFire, [[this won't be supported in Metrodroid|Unsupportable cards]].

In addition, single-use TfL tickets are either [[magnetic-stripe|unsupportable cards]] or Aztec Barcodes.

Unless otherwise specified, all values here are little endian.

## Oyster Classic

Despite being no longer issued, these are still valid for travel on TfL services.

Sector | Block | Content
-------|-------|---------
0      | 1     | Card magic (`964142434445464748494A4B4C4D0101`)
0      | 2     | All `FF`
1      | 0     | Configuration, serial number
1      | 1-2   | Balance
2      | 0-1   | _unknown_, writes alternate
14-15  | 0-2   | All `FF`

#### Configuration

