![PRESTO card](https://github.com/kyuweftea/metrodroid/blob/17cc943bd93b5add921b80542912965fc38b04ac/cardimages/android/drawable-hdpi/presto_card.png?raw=true)

PRESTO is a transit card used by various transit agencies in the Greater Toronto Area, Hamilton, and Ottawa, which are all within the Canadian province of Ontario. Although some transit agencies in Ontario use other cards (such as EasyGo in Waterloo), "Ontario, Canada" seems best to describe PRESTO's supported location.

### Card Format

The serial number is formatted as **312401 XXXX XXXX 00Y**. The X digits are stored in card and the Y digit is a Luhn check digit for all the 16 previous digits.

The card contains 2 applications: `0xff30ff` and `0x2000`.

#### Application 0xff30ff

This application contains a single, 32-byte long standard file: `0x08`.

First | Last | Length (bit) | Description
--- | --- | --- | ---
0 | 63 | 64 | the 8 bytes `1f000000 81000080`
64 | 84 | 21 | all bits `0`
85 | 108 | 24 |  the serial number digits labeled XXXX XXXX above, represented as an integer
109 | 116 | 8 | the byte `00`
117 | 130 | 14 | unknown
131 | 255 | 125 | all bits `0`

The 14 unknown bits don't appear to correspond to any information printed on the card. All bits remain unchanged after tapping the card.

#### Application 0x2000

This application contains 14 locked files.

File | Type | Length (bytes)
--- | --- | ---
`0x00` | Backup | 13
`0x08` | Standard | 52
`0x09` | Standard | 30
`0x0a` | Standard | 72
`0x0b` | Standard | 231
`0x0c` | Standard | 588
`0x0d` | Standard | 320
`0x0e` | Standard | 58
`0x0f` | Backup | 15
`0x10` | Standard | 360
`0x11` | Standard | 462
`0x12` | Standard | 36
`0x13` | Standard | 36
`0x14` | Standard | 36
