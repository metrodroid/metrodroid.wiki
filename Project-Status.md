This is a fork of the [original farebot project](https://github.com/codebutler/farebot), as upstream appears unmaintained.

I'm currently in the process of:

1. ~~Making this patched version available on Google Play~~ **DONE!** [Follow instructions here for access via Google Play](https://groups.google.com/forum/#!forum/farebot-m-beta).
2. Collecting the various branches and integrating pull requests from the parent project (mostly done)
3. Looking at the outstanding bugs and squishing them
4. Improving card support

This version:

* Builds on current Android Studio
* Handles fully locked cards better by throwing an error which indicates the status more clearly
* Supports Opal (Sydney, AU) cards
* Fix up some licensing issues

## About branches ##

I have a number of branches for Australian and New Zealander public transit smartcards, which are in progress.  These will be eventually be pulled into `master`.  If something is listed as in `master`, it means the mainline version supports this card (but this may not be the version in the Play Store).

My priority is to support cards which are easy to implement.

Card             | Branch  | Needs keys? | Identifiable? | Card Number   | Balance                    | Transaction History | Subscriptions
-----------------|---------|-------------|---------------|---------------|----------------------------|---------------------|---
[[AT HOP]]         | none yet | unknown | :ok: :unlock:  | unknown       | unknown                    | unknown             | unknown
[[Go card (SEQ)|Go (SEQ)]] | gocard  | :lock: hard | needs work :lock: | :ok: :lock:     | unknown :lock:                 | unknown :lock:            | n/a
[[Manly Fast Ferry]] | manlyff | :lock: easy | needs work :unlock: | :ok: :unlock: | :ok: :lock: | :ok: :lock: | n/a
[[Metrocard (Adelaide)]] | none yet | :unlock:    | :ok: :unlock: | unknown       | unknown                    | unknown             | unknown
[[Metrocard (Christchurch)]] | none yet | :lock: easy | needs work :unlock: | :ok: :unlock: | unknown | unknown | unknown
[[Myki]]       | myki    | :unlock:    | :ok: :unlock: | partial :unlock:       | unknown                    | unknown, probably restricted | unknown
[[Opal]] | master  | :unlock:    | :ok: :unlock: | :ok:          | :ok: :unlock:              | :lock:              | :ok: :unlock:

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