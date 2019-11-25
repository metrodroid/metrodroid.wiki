We often receive questions like:

"May I use my phone instead of my transit card?"

The answer is always "no" but exact details differ by card.

# MifareClassic, Mifare Ultralight and NfcV (aka ISO 15963)

Neither Android nor iOS (including iOS 13) have any API to emulate the cards that don't follow ISO 14443 or Felica

# Calypso, PBOC, DesFire, KSX 6924, Felica, CEPAS and EMV

All those cards have additional keys that can't be retrieved even if the usual transit data is readable. Without those keys it's impossible to emulate the card. The way how Google Pay, Apple Pay and similar services get around this for EMV is partnerships with card issuers that allows to get valid keys. Since Metrodroid is not affilated with any transit agency and in no such partnership, we can't provide any such emulation. For Suica we recommend using Google Pay (see https://www.blog.google/products/google-pay/add-suica-and-waon-google-pay-japan/ ) and for other cards please take your issue to both transit provider and to Google or Apple.