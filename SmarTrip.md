**SmarTrip** is a contactless smart card in use in Washington, DC, USA.  The system was developed by Cubic.

There are a couple of generations of cards in use:

1. Original cards (issued 1999 - 2012, manufactured until 2010), which don't appear to use a traditional ISO 14443 A/B modulation.

   These have a 16 digit serial number starting with `0020`, and [are no longer valid as of 2022][transition].

   [These _might_ be "Cubic GO CARD"][Contactless_Pmt_Report] (ISO 14B variant).  This is _different_ to the similarly-named [[Cubic-developed systems|Cubic Nextfare MFC]] in [[Brisbane|Go (SEQ)]] and [[Minneapolis|Go-To (Minneapolis)]] (which use MIFARE Classic).

   These cards are _unlikely to be readable with common NFC hardware in Android devices_.

2. Current cards (issued from 2012) are MIFARE Plus cards in SL3 mode, which [[is unsupportable|unsupportable cards]].

   These have a 16 digit serial number starting with `0167`.

News articles indicate that [the original cards were no longer manufactured as of 2010-09, and there was a 2-year stockpile][no-more-cards]. [A new supplier came online in 2012-05][new-cards], which is likely to be the switch to MIFARE Plus cards. 

[Contactless_Pmt_Report]: https://www.it.iitb.ac.in/~tijo/seminar/Contactless_Pmt_Report.pdf
[no-more-cards]: https://web.archive.org/web/20121111132219/http://www.washingtonpost.com/wp-dyn/content/article/2010/09/16/AR2010091606462.html
[new-cards]: https://web.archive.org/web/20120530205823/https://www.washingtonexaminer.com/local/transportation/2012/05/metro-get-new-cheaper-smartrip-cards-fall/663481
[transition]: https://www.wmata.com/fares/smartrip/gocard-replacement.cfm