## 2.9.22 ##

(Under development)

* Add support for [[Manly Fast Ferry]] (Sydney, AU).
* Added About screen, so now you can see what version you are running.
* Changed "Supported Cards" list to be in alphabetical order.
* Detects an absence of Mifare Classic hardware support, and reports this in the "Supported Cards" list and About screen.
* Improved Mifare Classic key management, keys no longer need to be in the correct order, and if a card uses the same key for all sectors, it only needs to be included once.

## 2.9.21 (first forked version) ##

* Add support for [[Opal]] (Sydney, AU)
* Builds on current Android Studio
* Handles fully locked cards better by throwing an error which indicates the status more clearly
* Fix up some licensing issues