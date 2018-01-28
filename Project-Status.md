This is a fork of the [original farebot project](https://github.com/codebutler/farebot), as upstream was (in 2015) unmaintained.

I'm currently in the process of:

1. Looking at the outstanding bugs and squishing them
2. Improving card support

So far, I have:

* Added support for Sydney's [[Opal]] and [[Manly Fast Ferry]] cards.
* Added support for Brisbane's [[Go card|Go (SEQ)]] and other [[Cubic Nextfare MFC]] cards.
* Added support for Perth's [[Smartrider]] and Canberra's [[MyWay]] cards.
* Added support for Hong Kong's [[Octopus]], Shenzhen Tong cards.
* Added support for Los Angeles' [[Transit Access Pass]].
* Added very limited support for Melbourne's [[Myki]] card.
* Made it build on Android Studio with the current SDK.
* Built more tools to aid in reverse engineering new cards.
* Fixed a lot of licensing problems with the upstream project.
* Removed all non-free components (Crashlytics and Google Maps).
* Significant improvements to handling of Mifare Classic and FeliCa cards.
* Added support for Mifare Ultralight.
* Opened up support for [easy translation](https://hosted.weblate.org/engage/metrodroid/), which has lead to the addition of many translations.

There's a lot more changes in my version.  The full story is in the [[Changelog]].

## About branches ##

I have a number of branches for Australian and New Zealander public transit smartcards, which are in progress.  These will be eventually be pulled into `master`.  If something is listed as in `master`, it means the mainline version supports this card (but this may not be the version in the Play Store).

My priority is to support cards which are easy to implement.

Card             | Branch  | Needs keys? | Identifiable? | Card Number   | Balance                    | Transaction History | Subscriptions
-----------------|---------|-------------|---------------|---------------|----------------------------|---------------------|---
[[AT HOP]]         | none yet | unknown | :ok: :unlock:  | unknown       | unknown                    | unknown             | unknown
[[Metrocard (Adelaide)]] | none yet | :unlock:    | :ok: :unlock: | unknown       | unknown                    | unknown             | unknown
[[Metrocard (Christchurch)]] | none yet | :lock: easy | needs work :unlock: | :ok: :unlock: | unknown | unknown | unknown

Key:

* :lock: - The card is at least partially locked, and needs encryption keys to acquire useful data.  When used in relation to a data field, it means that this data is only available with keys.
  * "hard" means that each card has unique keys, or key recovery has been otherwise unreliable (not all cards work).
  * "easy" means that all cards may have the same key, or key recovery has been reliable.
* :unlock: - The card has at least partial open read access, allows access to useful data, and does not require any keys.  When used in relation to a data field, it means that this data is available without keys.
* :ok: means that code is implemented to read this field.
* "Identifiable" means there is a reliable way to programatically detect what the card is.  This is a requirement in order for Farebot to work.
* "Card number" means that we can detect what the agency-specific card number is from the data on the card.
* "Balance" means we can read the card's current balance.
* "Transaction History" means we can read a journal of the transactions or trips made on the card.
* "Subscriptions" means that we can read things like automatic top-up status, or a travel pass, loaded on the card.

## Relationship to FareBot

I started hacking on FareBot in 2015, initially adding support for [[Opal]], providing a pull request.  The project looked abandoned at that stage, so I started releasing "Farebot M" which contained my modifications to enable further testing.  At this point, there had been no release on the Play Store since around 2013.

The upstream maintainer came back again in late 2015, refactored some of the code, and asked about merging again.  I obliged, and provided a new pull request.  This was then ignored for nearly a year.

I during the wait, I decided to formally fork the project, and continue upstream releases.  I changed the name to "Metrodroid" in the process.

Since 2016, some code from Metrodroid has been pulled into FareBot without action on my part.  FareBot has also since gotten a UI rewrite in Kotlin and major refactor of the codebase.
