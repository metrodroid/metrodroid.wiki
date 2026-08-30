**Breeze Card** is a public transit card in use in Atlanta, Georgia.  It is administered by **Metropolitan Atlanta Rapid Transit Authority (MARTA)**, and was a Cubic NextFare system. As of March 2026, they have transferred to **Better Breeze**, which is a Init system.

There are now 3 generations of Breeze Cards:

* **Blue cards** (16 digit serial number, starting with `0160`): These are [[Cubic Nextfare on MIFARE Classic|Cubic Nextfare MFC]] cards.  

  _[These are not valid for travel as of 2017-07-09][blue-shutdown]._

  Metrodroid presently (and erroneously) detects these as [[Transit Access Pass]] cards (another [[Cubic Nextfare MFC]] system).

* **Silver cards** (20 digit serial number, starting with `0162`): These are [[Cubic Nextfare on MIFARE DESFire|Cubic Nextfare MFD]] cards with no freely readable files, and are [[unsupportable|Unsupportable cards]].

  Because they use an invalid [[DESFire Application ID|DESFire Application IDs]] (`0x010000`), they cannot even be detected correctly!

* **Orange Cards with Chip** (Card number, Security Code): These are **Init EMV Cards** that seem to not carry any logs - just the card number, security code and other EMV data. 

[blue-shutdown]: https://www.breezecard.com/whats_new.aspx
[Better-Breeze]: https://www.breezecard.com/better_breeze.aspx

**Tickets**

Breeze tickets, as of 2026, seem to have had 2 variants:
- Breeze Tickets "v1" (Cubic NextFare)
- Better Breeze Tickets (Init)

**Breeze Ticket V1** is a Cubic NextFare Limited Use ticket utilizing Mifare Ultralight C. 3/48 pages are readable without key. As of August 2026, we do not know if that key is static or diversified, as all of the ticketing machines utilizing the old key have been removed and unable to preform the [BREAKMEIFYOUCAN!](https://breakmeifyoucan.com) exploit. 

**Better Breeze Tickets** are Init Limited Use Mifare Ultralight C cards. They have 44/48 pages readable - the last 4 being the key. The keys are diversified most likely from other init systems. Pages 16+ are locked as they currently are forever. There is ASCII of .ATL in the ticket data. These are invulnerable against the [BREAKMEIFYOUCAN!](https://breakmeifyoucan.com) attack as pages are locked for data changes. 