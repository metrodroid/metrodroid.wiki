## 2.9.22 ##

(Under development)

* Add support for [[Manly Fast Ferry]] (Sydney, AU). Requires encryption keys.
* **Clipper**: Add Oakland Airport transfer station [from upstream pull request](https://github.com/codebutler/farebot/pull/93).
* Added About screen, so now you can see what version you are running.
* Changed "Supported Cards" list to be in alphabetical order.
* Detects an absence of Mifare Classic hardware support, and reports this in the "Supported Cards" list and About screen.
* Improved Mifare Classic key management, keys no longer need to be in the correct order, and if a card uses the same key for all sectors, it only needs to be included once.

Development tools, in `extras` folder of source repository (not included on Play Store / APK release):

* Added `farebotxml_to_files.py`, a tool to create binary files of card dumps from Farebot.
* Added `find_in_bitfield.py`, a tool to find integers in an unknown bitfield.
* Added `textkeys_to_farebotkeys.py`, a tool to "compile" a text file with a newline-separated list of keys to Farebot's binary format.

## 2.9.21 (first forked version) ##

* Add support for [[Opal]] (Sydney, AU)
* Builds on current Android Studio
* Handles fully locked cards better by throwing an error which indicates the status more clearly
* Fix up some licensing issues