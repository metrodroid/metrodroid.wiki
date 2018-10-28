Following cards can't be supported for various reasons. This is not definitive as somebody might come up with novel approach to support them.

# Fully-locked Mifare Plus SL3

Until we have a reliable way to crack MiFare Plus operating in SL3 mode or agency agrees to allow reading, following cards can't be read:

* Kyiv metro cards manufactured in 2016 or later.
* Recent Washington D.C. Smartrip

# Fully-locked Mifare DESFire

Until we have a reliable way to crack DESFire or agency agrees to allow reading, following cards can't be read:

* Madrid Red Card
* Prague OpenCard/Litacka
* Thailand Rabbitcard (1)
* BEM Card (Thailand) 

Following cards are presumably Cubic DESfire. No readable sectors:
* Oyster, London
* Compass multi-trip, Vancouver (1)
* NY/NJ PATH SmartLink

While there are known DESFire attacks, the needed hardware is in hundreds to thousands of dollars.

Cards marked with (1) can't even be programmatically identified without a key

# Encrypted cards

Following cards look like containing just a high-entropy blob:

* Pittsburgh's "PortAuthority Connectix" (Mifare Ultralight)
* Single-trip MRT Singapore (Mifare Ultralight)
* Single-trip Ekarta in Yekaterinburg, Russia (Mifare Ultralight)

Note: it may turn out that the encryption is weak or even just an obfuscation and can be decrypted. But more dumps with detailed annotations are needed to figure it out.
