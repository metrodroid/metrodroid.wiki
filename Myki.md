Myki is the smart-card ticketing system in use in the state of Victoria, Australia. It is operated by PTV.

Myki are Mifare DESFire cards, with two applications, `0x11f2` and `0xf010f2`

All multi-byte values are stored in little-endian on the card, unless specified otherwise.

For convenience, it is recommended to reverse the bytes in the file.  Farebot's bit-reading code is all big-endian.

Offsets and lengths listed are measured in bits, and assume you have reversed the data.  Ranges listed do not include the end bit.

## Application `0x11f2` file `0xf` format

The file is 16 bytes long, and is the "metadata" file

Start | End | Length | Field description
-----:|----:|-------:|------------------------------------
8     | 16  | 8      | Card number (digit 15 / last digit)
64    | 96  | 32     | Card number (digit 7 - 14 inclusive)
96    | 128 | 32     | Card number (digit 1 - 6 inclusive)

## Application `0xf010f2` file `0xf` format

This file is 16 bytes long, and is the "balancedata" file.

Start | End | Length | Field description
-----:|----:|-------:|------------------------------------
96    | 128 | 32     | Card balance in cents??
