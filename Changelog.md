## 3.1.0

**[APK available](https://github.com/metrodroid/metrodroid/releases/tag/v3.1.0) (2025-11-14).**

**1% Production rollout and 100% Open Testing rollout in Google Play Store (2025-11-18).**

There hadn't been a new release of Metrodroid since 2019, and it's now 2025. 😞

A **lot** has happened in the world. I've been feeling pretty burned out on Android and transit card stuff, and so Metrodroid suffered a lot of neglect.

I'm aware there are a number of open issues in this release, and patches not yet merged. Because of 2025 Play Store policy changes which have prevented people from installing the app, the short term priority is to get _something_ out... even if it is a little rough around the edges.

I want to thank everyone who has contributed fixes to try and get the project building and moving again. I'm not sure what the longer-term future of Metrodroid looks like, but I know it will only work with people supporting it. ❤️ 

NB: [This list of changes is not complete](https://github.com/metrodroid/metrodroid/pulls?q=is%3Apr+is%3Amerged+created%3A%3E%3D2020-01-01):

* [Adds support for ATTO.uz cards](https://github.com/metrodroid/metrodroid/pull/803) (thanks @phcoder) :uzbekistan:
* [Adds support for HOLO cards](https://github.com/metrodroid/metrodroid/pull/800) (thanks @ninjas28 and @frozenpandaman) :us:
* [Adds support for Kyiv Digital cards and NDEF](https://github.com/metrodroid/metrodroid/pull/798) (thanks @phcoder) :ukraine:
* [Adds support for MRT Jakarta Multitrip cards](https://github.com/metrodroid/metrodroid/pull/713) (thanks @sybond) :indonesia:
* [Adds support for Tampere single-use cards](https://github.com/metrodroid/metrodroid/pull/697) (thanks @phcoder) :finland:
* [Adds support for Vladimir SitiCard](https://github.com/metrodroid/metrodroid/pull/694) (thanks @phcoder) :ru:
* Adds new stops for Leap [#702](https://github.com/metrodroid/metrodroid/pull/702) [#709](https://github.com/metrodroid/metrodroid/pull/709) (thanks @badrpc) :ireland:
* Add new data for Clipper [#701](https://github.com/metrodroid/metrodroid/pull/701) [#706](https://github.com/metrodroid/metrodroid/pull/706) [#857](https://github.com/metrodroid/metrodroid/pull/857) [#866](https://github.com/metrodroid/metrodroid/pull/866) (thanks @ejnguyen, @hufman) :us:
* Add new data for Go card [#720](https://github.com/metrodroid/metrodroid/pull/720) and more (thanks @micolous) :australia:
* Add new data for Podorozhnik [#740](https://github.com/metrodroid/metrodroid/pull/740) (thanks @phcoder) :ru:
* Amiibo: [Fix reading Amiibos that have never been written to](https://github.com/metrodroid/metrodroid/pull/733) (thanks @micolous)
* Clipper: [Fix vehicle numbers for LRV4 Muni vehicles](https://github.com/metrodroid/metrodroid/pull/715), [show line details for Ferry trips](https://github.com/metrodroid/metrodroid/pull/726/) (thanks @ejnguyen and @stefanor) :us:
* EMV HCE: [Detect Android-emulated cards, fix dumping from Google Pay, fix parsing bug](https://github.com/metrodroid/metrodroid/pull/809) (thanks @micolous)
* Go card: [Add agency names](https://github.com/metrodroid/metrodroid/pull/719) (thanks @micolous) :australia:
* Japan IC: [Update English translations of actions](https://github.com/metrodroid/metrodroid/pull/741), [identify non-Suica but IC-compatible cards](https://github.com/metrodroid/metrodroid/pull/712) (thanks @phcoder, @micolous) :jp:
* LAX TAP: [Update card graphic with new design](https://github.com/metrodroid/metrodroid/pull/773) (thanks @frozenpandaman) :us:
* Leap: [Fix Leap unlocker API URL](https://github.com/metrodroid/metrodroid/pull/840) (thanks @badrpc)
* MyWay: [Add support for Canberra Light Rail](https://github.com/metrodroid/metrodroid/pull/721) (thanks @micolous) :australia:
* ORCA: [Adds support for lines](https://github.com/metrodroid/metrodroid/pull/774) and [Seattle Light Rail](https://github.com/metrodroid/metrodroid/pull/764) (thanks @ninjas28) :us:
* OVC: [Update English translation of Card types](https://github.com/metrodroid/metrodroid/pull/742/) (thanks @phcoder) :netherlands:
* Zolotaya Korona: [Show discount types](https://github.com/metrodroid/metrodroid/pull/695) (thanks @phcoder) :ru:
* Android: [Update for Android SDK 36](https://github.com/metrodroid/metrodroid/pull/882) (thanks @phcoder)
* Android: [Fix layout issues when using large fonts on Android](https://github.com/metrodroid/metrodroid/pull/745) (thanks @micolous)
* Android: [New Material Design UI](https://github.com/metrodroid/metrodroid/pull/662) (thanks @phcoder)
* Android: Fix mapping provider (thanks @micolous) 🗺️ 
* Android: Entries in the card scan history list now respond to touches from the full width of the screen
* FeliCa: [Request Specification Version during dumps](https://github.com/metrodroid/metrodroid/pull/711) (thanks @micolous)
* JVM CLI: [Rewrite smartcard support to use a new PC/SC-based API](https://github.com/metrodroid/metrodroid/pull/714) (thanks @micolous)
* JVM CLI: [Localize the CLI](https://github.com/metrodroid/metrodroid/pull/801) (thanks @phcoder)
* [Fix importing MCT files with unauthorised sectors](https://github.com/metrodroid/metrodroid/pull/780) (thanks @phcoder)

Tooling changes:

* [Deterministically serialise MdST data](https://github.com/metrodroid/metrodroid/pull/727) (thanks @stefanor)
* mfcdump_convert.py: [Add support for Mifare Plus 2K cards in conversion script](https://github.com/metrodroid/metrodroid/pull/724) (thanks @AetherEternity)
* [Fix tests for Clipper](https://github.com/metrodroid/metrodroid/pull/729) (thanks @stefanor)
* [Fix build issue on iOS](https://github.com/metrodroid/metrodroid/pull/734) (thanks @ejnguyen)
* [Run linter checks in Travis CI](https://github.com/metrodroid/metrodroid/pull/696) (thanks @phcoder)
* [Fix several test failures](https://github.com/metrodroid/metrodroid/pull/810) (thanks @micolous)

## 3.0.0

**100% Production rollout in Google Play Store (2019-11-25).**

**Beta rollout in Google Play Store (2019-11-02).**

* Adds support for [iOS 13](https://www.metrodroid.org/metrodroid/ios) :iphone: (on iPhone 7 and later) and [an experimental Java SE CLI](https://github.com/metrodroid/metrodroid/tree/master/jvmcli) :coffee:   (**note:** This is not yet available on the App Store, due to a licensing issue which is not yet resolved. If you have an iOS Developer Certificate, you should be able to deploy a build to your own device(s).)
* Adds support for [blue HSL cards](https://github.com/metrodroid/metrodroid/pull/539), [Waltti](https://github.com/metrodroid/metrodroid/pull/588) :finland:
* Adds support for [Cifial cards](https://github.com/metrodroid/metrodroid/pull/623)
* Adds support for reading serial number of [Fribourg TPF card](https://github.com/metrodroid/metrodroid/pull/615) :switzerland:
* Adds translations for Brazillian Portuguese (@MarlonColhado)
* [Fix null trips with SLaccess](https://github.com/metrodroid/metrodroid/pull/578)
* [Fix issue where Amiibo would not be detected on some devices](https://github.com/metrodroid/metrodroid/pull/533)
* [Fix issue where currency values could not be read by a screen reader](https://github.com/metrodroid/metrodroid/pull/574)
* [Fix showing passenger count when no company name is present](https://github.com/metrodroid/metrodroid/pull/546)
* [Fix unsupported plurals that have no explicit numeral](https://github.com/metrodroid/metrodroid/pull/558)
* [Fix zero-date transactions on Troika](https://github.com/metrodroid/metrodroid/pull/541)
* [Fix layouts with right-to-left languages](https://github.com/metrodroid/metrodroid/pull/573)
* Fixes a couple of crash bugs impacting Android v4.3 and earlier (Jelly Bean)
* Adds new data for Adelaide Metrocard, Bonobus, Compass, Gautrain, Leap, Lisboa Viva, Rav-Kav, RicaricaMi, ORCA, OùRA and Touch 'n' Go
* [Localize Umarsh region codes](https://github.com/metrodroid/metrodroid/pull/549)
* [Adds support for MIFARE Plus cards](https://github.com/metrodroid/metrodroid/pull/579) (requires encryption keys)
* [Supported cards list now grouped by region](https://github.com/metrodroid/metrodroid/pull/590)
* [Show raw fields for RicaricaMi](https://github.com/metrodroid/metrodroid/pull/548)
* [Adds search function to history](https://github.com/metrodroid/metrodroid/pull/610)
* [Adds support for reading Farebot's JSON format](https://github.com/metrodroid/metrodroid/pull/592)
* Improves parsing of Bonobus and Lisboa Viva cards

## 2.9.43

**100% Production rollout in Google Play Store (2019-07-28).**

* [Adds support](https://github.com/metrodroid/metrodroid/pull/487) for Amiibo :jp:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/473) for Kazan transport card :ru:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/514) for Santiago de Chile bip! :chile:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/483) for Umarsh cards (Crimea Trolleybus and many cities in Russia)
* [Adds support](https://github.com/metrodroid/metrodroid/pull/499) for Warszawska Karta Miejska :poland:
* [Adds monthly and yearly subscription codes for RicaricaMi](https://github.com/metrodroid/metrodroid/pull/482) :it:
* [Adds support for travel passes on Touch n' Go](https://github.com/metrodroid/metrodroid/pull/506) and treats road tolls natively :malaysia:
* [Adds Samara garden-dacha cards and Orenburg cards for Zolotaya Korona](https://github.com/metrodroid/metrodroid/pull/484) :ru:
* [Adds support for Troika's Druzhinnik cards](https://github.com/metrodroid/metrodroid/pull/509) :ru:
* [Fixes incorrect times on Kartu Multi Trip](https://github.com/metrodroid/metrodroid/pull/522) :indonesia:
* [Various Intercode (France) improvements](https://github.com/metrodroid/metrodroid/pull/485) :fr:
* [Now shows both MIFARE Classic keys in raw view when available](https://github.com/metrodroid/metrodroid/pull/465)
* [Fixes reading MIFARE Classic dumps inside a ZIP file](https://github.com/metrodroid/metrodroid/pull/508)
* [Fixes the "share all" function from the card list screen](https://github.com/metrodroid/metrodroid/pull/503)
* [Fix a crash on incomplete MIFARE Classic read](https://github.com/metrodroid/metrodroid/pull/530)
* [Workaround a bug in Android 9 where selecting "NFC settings" goes to the wrong screen](https://github.com/metrodroid/metrodroid/pull/523)
* Adds some new card artwork
* Many under-the-hood cleanups and bug fixes

### Known issues

* [Some **CEPAS (Singapore)** cards cannot be read due to a bug in their firmware](#singapore-cepas)
* [**Oyster** support is still limited](#oyster)

## 2.9.42

**100% Production rollout in Google Play Store (2019-07-11).**

Minor release to fix issue in v2.9.41:

* Removes broken "copy all" / "share all" buttons from Card List screen. You can still copy and share single cards, and save either a single or all cards.

[See 2.9.41 notes below for complete changes since 2.9.40 and release notes](#2941).

## 2.9.41

**Replaced by 2.9.42.**

* [Adds support for EMV (credit / debit) cards](https://github.com/metrodroid/metrodroid/pull/379) :earth_africa:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/387) for Komuterlink :malaysia:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/442) for Pisa Carta Mobile and single-use tickets :it:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/447) for Metromoney :georgia:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/434) for first-generation [[Oyster]] :gb:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/462) for Hafilat :united_arab_emirates:
* [Reads the serial number of Nol](https://github.com/metrodroid/metrodroid/pull/460) :united_arab_emirates:
* [Adds new stations for EZ-Link from Farebot](https://github.com/metrodroid/metrodroid/pull/385)
* [Adds new stations for ORCA from Farebot](https://github.com/metrodroid/metrodroid/pull/386)
* [Fixes an issue where PortAuthority cards would be detected as CharlieCard with bogus values](https://github.com/metrodroid/metrodroid/pull/429). PortAuthority is not supported at this time.
* [Fixes issues with some Mobib cards](https://github.com/metrodroid/metrodroid/pull/446)
* [Adds support for importing binary MFC dump files](https://github.com/metrodroid/metrodroid/pull/388)
* [Adds support for some DESFire cards with locked directory lists](https://github.com/metrodroid/metrodroid/pull/438)
* Several readers now use a new "raw fields" option (available in developer settings)
* Work-around [incorrect reporting of MIFARE Classic support on Google Pixel 3 and 3a](https://issuetracker.google.com/issues/135168804). They all support MIFARE Classic!
* Fixed: On Android 4.3 and later, [now opens "NFC settings" instead of "wireless settings" when NFC is turned off](https://github.com/metrodroid/metrodroid/commit/306e56be2a87d0ef20bb223b23a71b8a43c1c410).
* Adds artwork for many supported cards.
* Many refactorings and cleanups.

### Known issues
#### Singapore CEPAS

[Some **Singapore (CEPAS)** cards are not detected by Android](https://github.com/metrodroid/metrodroid/issues/366). This is caused by a combination of bugs in the card firmware and Android. This appears to _primarily_ impact NETS FlashPay cards, but some EZ-Link cards (eg: Singapore Tourist Pass) are _also_ impacted.

Cards with this bug have two detectable symptoms:

1. When using Metrodroid: holding the card to a device does not read at all, and there is no audible indication that a card was detected.  However, there is communication between the card and the device (which [can be detected with an ISO 14443B sniffer](https://github.com/metrodroid/metrodroid/issues/366#issuecomment-489089666)).

   The same symptom can be seen in NXP TagInfo with _reader mode off_.

2. When using NXP TagInfo with _reader mode on_: when holding the card to a device, [TagInfo will detect the same card repeatedly](https://github.com/metrodroid/metrodroid/issues/366#issuecomment-489283883) (about once per second).

In some devices (eg: Google Pixel 3a), trying to read one of these cards **can crash the NFC stack on the phone**.  Fixing it requires either turning NFC off and then on again, using another app (which implements _reader mode_), or rebooting the device.

It _might_ be possible to work around this issue in Metrodroid by implementing _reader mode_, [which gives more direct control of the NFC controller][reader-mode] (preventing Android from triggering these bugs in the card).  However, this requires significant changes to Metrodroid to implement.

#### Oyster

The **[[Oyster]]** card reader shows transaction event date and time, but does not show what they are or how much they cost.  This reader is still under active development.

Second-generation cards (issued after 2009-12, which have a "D" in the printed lower-left corner of the card) are [[fully locked DESFire cards with no readable sectors|unsupportable cards]].

This also does not work with [[ITSO]]-compatible travelcards, even if you have loaded a TfL season ticket on the card.

#### EMV

The **[[EMV]]** card reader does not read transactions from all bank cards -- this is a limitation of the card itself.

Merchant identification is generally _not_ available.

[reader-mode]: https://developer.android.com/reference/android/nfc/NfcAdapter.html#enableReaderMode(android.app.Activity,%2520android.nfc.NfcAdapter.ReaderCallback,%2520int,%2520android.os.Bundle)

## 2.9.40

Minor release to fix issues in v2.9.38 and v2.9.39.

* [Fixes reading MIFARE Ultralight C cards](https://github.com/metrodroid/metrodroid/pull/397)

## 2.9.39

**Replaced by v2.9.40.** Minor release to fix issues in v2.9.38.

* [Fixes reading _non-EV1_ MIFARE Ultralight cards](https://github.com/metrodroid/metrodroid/pull/384) (used by [[Clipper]] single-ride tickets and others)
* [Fixes reading old T-Money dump files](https://github.com/metrodroid/metrodroid/pull/389) that don't have `<extra-records>` tag
* [Adds support](https://github.com/metrodroid/metrodroid/pull/382) for Touch 'n Go :malaysia:
* Fix issue with hex-encoding integers in raw data displays

## 2.9.38

**Replaced by v2.9.40.**

* [Adds support](https://github.com/metrodroid/metrodroid/pull/374) for Otago Gocard :new_zealand:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/374) for Rotorua SmartRide :new_zealand:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/364) for Waikato [[BUSIT]] :new_zealand:
* Adds support for Wellington [[Snapper]] :new_zealand:
* [[Go (SEQ)]]: Add many new station IDs, Go Access and seeQ support :australia:
* [[Metrocard (Adelaide)]]: Adds new route IDs :australia:
* [[Metrocard (Christchurch)]]: Add note about new, fully-locked DESFire cards, and bus company names :new_zealand:
* [[Octopus]]: Fixes wrong balance :hong_kong:
* [[Podorozhnik]]: [Adds all remaining stations on the St Petersburg Metro](https://github.com/metrodroid/metrodroid/pull/371) :ru:
* [Show subscription IDs](https://github.com/metrodroid/metrodroid/pull/328)
* Adds menu item to deduplicate scans
* New JSON file format used for internally storing cards. Existing XML files can still be read.
* DESFire: Show MFC AIDs (NXP AN10787) in raw data view.
* FeliCa: Rewritten, faster and more reliable reader. Adds missing codes for [[Edy]] :jp: and [[Kartu Multi-Trip]] :indonesia: in raw data view.
* Lots of cleanups, refactoring, porting to Kotlin (77%!), extra tests for ISO7816 and MFC cards

## 2.9.37

* [Adds support](https://github.com/metrodroid/metrodroid/pull/224) for Beijing, Wuhan Tong, City Union and TUnion :cn: 
* [Adds support](https://github.com/metrodroid/metrodroid/pull/220) for [[Clipper]] Ultralight cards :us:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/217) for [[Kiev metro card]] :ukraine: 
* [Adds support](https://github.com/metrodroid/metrodroid/pull/216) for [[Metrocard (Adelaide)]] :australia: 
* [Adds support](https://github.com/metrodroid/metrodroid/pull/242) for Orlando SunCard :us:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/244) for [[Rejsekort]] :denmark: and Stockholm SLAccess :sweden: 
* [Adds support](https://github.com/metrodroid/metrodroid/pull/237) for Selecta :fr:
* [Adds support](https://github.com/metrodroid/metrodroid/pull/228) for [[TartuBus]] :estonia: 
* Adds support for [[Zolotaya Korona]] cards (Krasnodar, Yaroslavl, and other locations) :ru:
* Detects Prague Litacka :czech_republic:
* Reads serial on [[AT HOP]] :new_zealand: 
* [[OVC]]: [Fixes balance retrieval](https://github.com/metrodroid/metrodroid/pull/260), [switch to EN1545 parser](https://github.com/metrodroid/metrodroid/pull/263)
* [Fixes a potential crash when viewing a card with a large number of purses or subscriptions](https://github.com/metrodroid/metrodroid/pull/261)
* Adds more stop locations for EasyCard and RicaricaMi.
* Adds support for dumping SFI files on ISO7816 cards.
* [Works around a bug on Oppo Find7 which incorrectly reported it _didn't_ support MIFARE Classic](https://github.com/metrodroid/metrodroid/pull/258)
* Multiple fixes for importing or exporting large card databases
* [nfc-felica-lib moved into project proper](https://github.com/metrodroid/metrodroid/pull/255)
* [Adds support for importing MIFARE Classic Tool dump files](https://github.com/metrodroid/metrodroid/pull/252)
* Lots of code cleanup/refactoring

## 2.9.36

* Adds support for [[CharlieCard]], [[Go-to (Minneapolis)]] and [[Ventra]] :us: 
* Adds support for [[Envibus, Navigo, OùRA, TaM and TransGironde (Intercode)|Intercode]] :fr:
* Adds support for reading [[IstanbulKart]] serial numbers :tr:
* Adds support for [[Mobib]] cards :belgium: 
* Adds support for [[Leap]] :ireland:
* Adds support for [[RicaricaMi]] :it:
* Adds support for reading [[Strelka]] serial numbers :ru: 
* [[Clipper]]: Adds _VTA Light Rail_ stations.
* [[HSL]]: Fixes reader.
* [[Kartu Multi Trip]]: Adds many stations.
* [[Orca]]: Adds new stations.
* [[Suica]]: The two most recent trips now have times available.
* Detects blank MIFARE Classic cards.
* Fixes black-on-black text in lists on Android 4.4 (API 19) and earlier.
* _MIFARE Classic_: now supports JSON key format, and "static" keys that can be used on many cards.


## 2.9.35

* Adds support for [[Podorozhnik]] and [[Troika]] :ru:
* Adds support for new FeliCa-based [[Kartu Multi Trip]] cards :indonesia: 
* Adds support for new ISO7816-based [[Shenzhen Tong]] cards :cn: 
* Adds support for [[Opus]] and Ultralight-based [[Compass]] cards :canada:
* Adds support for [[Rav-Kav]] :israel:
* Adds support for [[T-Money]] :kr:
* Adds Indonesian and Russian translations.
* [Multi-purse cards now display all purse balances on the balance screen](https://github.com/metrodroid/metrodroid/pull/59) (for hybrid [[Podorozhnik]]/[[Troika]] and [[Hu Tong Xing|Octopus]] cards)
* [[Clipper]]: [Fixes a crash-bug](https://github.com/metrodroid/metrodroid/pull/49), and adds some new station IDs.
* [New supported card list design based on Farebot](https://github.com/metrodroid/metrodroid/pull/57).
* Single cards can now be saved to a file on Android 4.4+ from the Advanced Card Info screen.
* [Storage permissions are no longer requested on Android 4.4+](https://github.com/metrodroid/metrodroid/pull/50)
* [Card serial numbers are shown as a subtitle](https://github.com/metrodroid/metrodroid/pull/56)
* [Saving files to Google Drive no longer results in empty files](https://github.com/metrodroid/metrodroid/pull/155)
* Suica: [Fix a crash when opening the map](https://github.com/metrodroid/metrodroid/pull/154)
* EZ-Link: [Various fixes](https://github.com/metrodroid/metrodroid/pull/152), station list updates
* MIFARE Ultralight: Empty cards are now handled.

Backend / API changes:

* Adds support for reading ISO 7816 cards and from the [[Calypso]] application.
* [Improves support for MIFARE Ultralight cards](https://github.com/metrodroid/metrodroid/pull/47), adds support for NTAG213, NTAG215, NTAG216.
* CEPAS, HSL, [Orca](https://github.com/metrodroid/metrodroid/pull/60): Date and time handling clean-ups.
* `CompatTrip`, `Refill` and `RefillTrip` have been removed.
* New `TransitBalance` and `TransitCurrency` APIs (all readers have been migrated).
* `TransitData` now supports multiple balances (`TransitData#getBalances`).
* [Manufacturing information has been refactored.](https://github.com/metrodroid/metrodroid/pull/55)
* [Sharing card data now uses the correct MIME type.](https://github.com/metrodroid/metrodroid/pull/52)

## 2.9.34 ##

* Timezone support added for most cards. You can now optionally display the time of your trip in your local timezone.
* [[Clipper]]: Fix issue where travel times were incorrect by 2.5 minutes.
* [[Opal]]: Fix incorrect travel times on daylight savings time change days.
* New icon, which has [adaptive shapes on Android O and later](https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive.html). The new icon will also display on older versions of Android, but won't adapt in shape. 
* New transport mode icons, from NotoEmoji, which use vectors.
* [New station database format (MdST)](https://github.com/metrodroid/metrodroid/blob/master/extra/mdst/README.md), which reduces on-disk size and removes the need to copy the stop database into the cache.
* Some larger card images have been converted to JPEG to reduce size.
* Android Support Library now only includes needed components, to reduce size.
* _Android 5.0 and later:_ When using a screen reader, Metrodroid can now provide hints to it about what language station names are written in using [LocaleSpan](https://developer.android.com/reference/android/text/style/LocaleSpan.html). This improves the pronunciation of place names, particularly in Japanese. This works with Google Talkback.
* Many accessibility improvements.

## 2.9.33 ##

* Adds experimental support for [[Metrocard (Christchurch)]] :new_zealand:
* Adds generic reader for [[ERG cards on MIFARE Classic|ERG MFC]], based on the [[Manly Fast Ferry]] reader.
* [[Opal]]: Handle unknown status `0xc` (tap on rejected).
* `ReadingTagActivity`: The "reading card" screen now shows what it is doing. MIFARE Classic _really is that slow_.
* Fixes some internationalisation issues (hard-coded strings).
* Fixes obfuscation flags not always updating.
* Fixes button sizing issue on main screen.
* Fixes build issue for F-Droid.

Card reader changes:

* _MIFARE Classic_: Now tries the "other key" for a sector with a known key on file, in case you got Key A/B mixed up. Now picking Key A or B only sets the priority with which it attempts first authentication (which is consistent with the behaviour when "other" keys are tried.  The Key A/B setting is only really useful when permission bits locked down for one of the known keys ([see page 11 and 12 of the datasheet](https://www.nxp.com/docs/en/data-sheet/MF1S50YYX_V1.pdf)), and you get a successful authentication but permission bits say the sector or some of the blocks are not readable.
* _MIFARE Classic_: Use the standard Android check for MIFARE Classic on the about screen. The previous check incorrectly reported the Google Pixel 2 and Lenovo P2 as not supporting MIFARE Classic, but the cards would still work. [See Issue #40 for details.](https://github.com/metrodroid/metrodroid/issues/40)
* _MIFARE DESFire, MIFARE Ultralight_: Fully locked cards now show a special message (like MIFARE Classic).
* _MIFARE Ultralight C/EV1:_ Fixes "IOException" message when viewing (fully or partially) locked cards.
* _MIFARE Ultralight C/EV1:_ Cards are now read to their full length.

API changes:

* Most classes have moved to the `au.id.micolous.metrodroid` namespace.
* `Trip.getTimestamp` and `Trip.getExitTimestamp` have been replaced by `Trip.getStartTimestamp` and `Trip.getEndTimestamp`. `TripCompat` provides a workaround for providers that haven't yet been migrated.
* `Trip.getRouteName`, `Trip.get{Start,End}Station{,Name}?`, and `Trip.get{,Short}AgencyName` now have stub implementations so providers that don't support these fields no longer need to explicitly stub it out.

## 2.9.32 ##

* Adds [[Obfuscation Mode]].
* *CEPAS:* Fix a crash with some unknown card format (likely from France).
* *Mifare Classic:* Fix a crash when viewing raw details when the card has been moved out of the field.
* [[Cubic Nextfare MFC]]: Support negative balances, handle balances better when version field overflows, hide null records.
* *Go card:* Add new stop IDs.
* Allows more mime types in card importer.
* Removes "Save to USB Storage" (which saves to a fixed location) option, which has been replaced with "Save to File" (which uses a file browser) for some time now.
* Updates Leaflet to 1.2.0.

## 2.9.31 ##

* Adds support for [[SmartRider]] (WA, Australia).
* Adds translations in Dutch thanks to @Vistaus, French thanks to @Albirew, Hebrew thanks to @steets250
* [[MyWay]]: Auto-detect card by common key, which works on cards scanned with v2.9.31 and later.
* MFC: Make key available in `ClassicSector`.

## 2.9.30 ##

* [[Cubic Nextfare MFC]]: Implement card expiry date (fixes #24), fixes subscription parser issue (fixes #28).
* [[Bilhete Único]]: Disable by default to avoid false positives with other agencies using Fudan Microelectronics FM11RF08 cards (#27).
* [[Transit Access Pass]]: Unknown Metro Bus routes now display the route ID.
* Adds support for [[MyWay]] (ACT, Australia), can be enabled in preferences.
* Work around an issue with reading MIFARE Classic cards present on HTC One M7, M8 and Sony Xperia Z with Android 5.x, as well as Galaxy Nexus with CyanogenMod 13.
* Improves detection of MIFARE Classic support to work around some vendor bugs.
* Fixes an authentication bug affecting Mifare Classic cards using MIFARE Application Directory or NFC Forum keys in slot A.
* Fix a permissions issue affecting some new installs on Android 6 and later.
* Clean up and improvement of `extras` Python scripts.

## 2.9.29 ##

* Improve reliability authenticating with Mifare Classic cards.
* Adds support for [[Octopus]] (Hong Kong), Shenzhen Tong and [[Transit Access Pass]] (Los Angeles, CA, US).
* Adds a generic reader for [[Cubic Nextfare MFC]] (based on Go card reader).
* *Export to USB Storage* now allows you to pick a location on Android 4.4 (KitKat) and later.
* *Go card:* Fares are now retrieved from the card, so should work with all stations. Added 7 extra stations. Now detects Adult and Concession cards.
* Turned on Proguard to reduce binary size.
* `compile_stops_from_gtfs.py` can now work when `feed_info.txt` is missing from the archive.
* `mfcdump_to_farebotxml.py` now emits a per-card `label` attribute, which Metrodroid handles, to make differential card analysis much easier.

## 2.9.28 ##

* Now requires Android 4.1 (API Level 16). Map display was broken on earlier versions.
* Added support for viewing raw FeliCa data.
* Added support for Mifare Ultralight, including raw data.
* Fixed an issue where 2 trips in the same month, different days, but same day of week, with no other trips between them, would not show the date header on the earlier trip ([Issue #15](https://github.com/metrodroid/metrodroid/issues/15))
* *Go card:* Added 11 extra stops, thanks to data donations from [Brisbane Coder Club](http://www.meetup.com/Brisbane-Coder-Club/).
* *Go card:* Implement fare calculation, with [some limitations](https://micolous.github.io/metrodroid/seqgo.html).
* Added option for custom tile server URLs on map displays.
* Added support for FeliCa to farebotxml_to_files.py

## 2.9.27 ##

* Farebot M is now Metrodroid.
* Implemented support for reading the card number from [[Myki]] (Melbourne, AU).
* Last digit of [[Go Card|Go (SEQ)]] (Brisbane, AU) is now read.
* Improved handling of Mifare DESFire cards, including adding support for value files.
* Fixed support for NETS Flashpay (Singapore) cards which are also credit cards (patch by @chrisplus).
* Japanese translation improved greatly (thanks to @naofum).
* Trips and Refills are now combined into History for all cards.
* Google Maps have been replaced by Leaflet and [StackPtr tiles](https://github.com/stackunderflow-stackptr/stackptr_tools/tree/master/osm-bright).
* nfc-felica-lib no longer included as a static JAR, and is now a submodule.

## 2.9.26 ##

* Update Google Play Services to a version just requiring the Maps component, significantly reducing size and permissions.

## 2.9.25 ##

* Fix an issue where notes were jumbled for the Supported Cards list.

## 2.9.24 ##

Not released on Google Play Store.

* Added basic support for Go card (Brisbane and South East Queensland, AU).  Requires encryption keys (which are unique to each card) and device with Mifare Classic support.  Limited stop support.
* Added card identification support for Adelaide Metrocard, AT HOP and Myki.
* Fixed importing individual cards from XML files.
* In the map view, the start of the trip is now the green marker, and the end of the trip is now the red marker. Previously, this was reversed.
* Redesigned the supported card list to be more intuitive.
* Refactored code for support databases (Felica, Go card, OVC).

Development tools, in `extras` folder of source repository (not included on Play Store / APK release):

* New tools: compile_stops_from_gtfs, mfcdump_to_farebotxml
* farebotxml_to_files: now supports individual card exports
* find_in_bitfield: now shows positions relative in record
* stops-dot-farebot-m: New site for reporting unknown stops, used for Go card.


## 2.9.23 ##

**Current prod version on Google Play**

* Minor bug fixes and refactoring.
* Crashlytics and Fabric (application performance monitoring) have been removed.

## 2.9.22 (beta only) ##

* Add support for [[Manly Fast Ferry]] (Sydney, AU).  Requires encryption keys (which are unique to each card) and device with Mifare Classic support.
* **Clipper**: Add Oakland Airport transfer station [from upstream pull request](https://github.com/codebutler/farebot/pull/93).
* Added About screen, so now you can see what version you are running. (Issue #3)
* Changed "Supported Cards" list to be in alphabetical order.
* Date and time formatting used in the application now obeys system settings. (Issue #5)
* Detects an absence of Mifare Classic hardware support, and reports this in the "Supported Cards" list and About screen. (Issue #4)
* Improved Mifare Classic key management. Keys no longer need to be in the correct order, and if a card uses the same key for all sectors, it only needs to be included once.
* Fixed an issue where the back button did not always work on the License screen.
* Reduced the size of the card images by about 1MB.

Development tools, in `extras` folder of source repository (not included on Play Store / APK release):

* Added `farebotxml_to_files.py`, a tool to create binary files of card dumps from Farebot.
* Added `find_in_bitfield.py`, a tool to find integers in an unknown bitfield.
* Added `textkeys_to_farebotkeys.py`, a tool to "compile" a text file with a newline-separated list of keys to Farebot's binary format.

## 2.9.21 (first forked version, beta only) ##

* Add support for [[Opal]] (Sydney, AU)
* Builds on current Android Studio
* Handles fully locked cards better by throwing an error which indicates the status more clearly
* Fix up some licensing issues