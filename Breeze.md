**Breeze Card** is a public transit card in use in Atlanta, Georgia.  It is administered by **Metropolitan Atlanta Rapid Transit Authority (MARTA)**, and is a Cubic Nextfare system.

There are two generations of Breeze Cards:

* **Blue cards** (16 digit serial number, starting with `0160`): These are [[Cubic Nextfare on MIFARE Classic|Cubic Nextfare MFC]] cards.  

  _[These are not valid for travel as of 2017-07-09][blue-shutdown]._

  Metrodroid presently (and erroneously) detects these as [[Transit Access Pass]] cards (another [[Cubic Nextfare MFC]] system).

* **Silver cards** (20 digit serial number, starting with `0162`): These are [[Cubic Nextfare on MIFARE DESFire|Cubic Nextfare MFD]] cards with no freely readable files, and are [[unsupportable|Unsupportable cards]].

  Because they use an invalid [[DESFire Application ID|DESFire Application IDs]] (`0x010000`), they cannot even be detected correctly!



[blue-shutdown]: https://www.breezecard.com/whats_new.aspx