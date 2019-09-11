Tampere uses Mifare desfire card

It has 3 applications:
* `0x30302` contains 1 file: `2` which contains card number as ASCII
* `0x30202` contains no files
* `0x121ef` is the main application with 7 files

Main application files:

* File `1`. This is a value file with value being balance in cents
* File `2`
* File `3`. This is a record file with records being the transaction log
* File `4`. This file contains personal data
* File `5`
* File `6`
* File `7`. This contains the card serial number

