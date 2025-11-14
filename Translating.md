> [!WARNING]
> As at 2025-11-14, the Weblate integration is currently broken – @micolous needs to fix this.

[![Translation status](https://hosted.weblate.org/widgets/metrodroid/-/svg-badge.svg)][weblate] 

Thanks for your interest in translating Metrodroid!

[Metrodroid uses Weblate to manage translations][weblate].  In order to submit translations with Weblate, you'll need to [sign up for a Weblate account][weblate-register] -- this supports OAuth (third-party registration) with multiple services (including GitHub!)

The source files contain many contextual comments.  If you have any questions, [please open an issue on GitHub][issues], and we can help!

There are three key rules for translating:

1. **Do not submit AI or machine translations (eg: Google Translate).**

   Most machine translation services expressly prohibit use in this way, and it generally results in a low quality translation. We are [railfans][]! 😄 

2. **Do not update the source text through Weblate.**

   Please submit a pull request through GitHub instead.

3. **For dialect translations, only provide translations where there are grammatical or spelling differences with other dialects.**

   There is no need to copy and paste translations between dialects – Android will handle this automatically.

The translations are divided into two components (sections):

* [Market][] ([market.xml][]): These are shown on the Google Play Store listing. [More details...](#market-google-play-store)

* [Strings][] ([strings.xml][]): These are shown in Metrodroid itself. [More details...](#strings)

There is also [some guidance for developers](#for-developers).

## Market (Google Play Store)

**Source file:** [market.xml][]

This file is used for strings on [the Google Play store listing][play-listing]. An screenshot of the listing for "English (Australia)", with string IDs, is shown below:

![Screenshot of Metrodroid's Google Play Store listing in English (Australia)](https://user-images.githubusercontent.com/246847/176587941-ca9a2694-a736-481b-bff7-7bab4a195796.png)

String | Required | Display | Maximum length | Description
------ | -------- | -------------- | ------------ | ------
`market_title` | Optional | One line | 50 characters | [Metrodroid's name](#metrodroids-name). Required only if it is not "Metrodroid".
`market_short_desc` | Required | One line | 80 characters | [Short description](#short-description), shown in search results, and at the top of the listing page.
`market_long_desc` | Required | Many lines | 4000 characters | [Long description](#long-description), shown when users expand "more info" on the listing. This contains a list of every card Metrodroid supports, and will be updated whenever there are new cards.
`market_changelog_generic` | Required | Many lines | 500 characters | Generic release notes, used whenever there isn't something more specific.
`market_changelog_${NUMBER}` | Nice to have | Many lines | 500 characters | Release notes for a specific version of Metrodroid. Only the entry with the _highest_ number is needed. We'll add a new entry for the next release when it is close to being ready.

General tips:

* The maximum length is a _hard limit_ enforced by the Google Play Store.

* Some strings can be displayed across _many lines_. These use a literal `\n` to mark each new line. For example, `hello\nworld` becomes:

  ```
  hello
  world
  ```

* Any line breaks in XML will be removed. You _may_ include them (for readability), they just won't be used, eg:

  ```
  First line.\n
  Second line.\nThird line
  also third line.\n
  Fourth line.
  ```

* The listing only advertises reading _some_ cards. This statement is very broad: Metrodroid doesn’t work with all transit cards, it doesn’t support all card technology that an Android device may support, and phones may not support certain card types (eg: MIFARE Classic).

* [market_strings.py][] renders all the `market.xml` files, and will run basic validity checks on all available languages.

* You don't need to worry about creating screenshots. Metrodroid's maintainers will take care of this, and add in some examples of local cards (eg: showing Suica in Japanese).

If you'd like advice about any of this, please [open an issue on GitHub][issues]. If we (the maintainers) have any issue, we can always edit or revert things.

### Short description

The short description in English is:

> Metrodroid reads information from some NFC smartcards for public transport.

Just translating this is good enough, and you can then move on to the [long description](#long-description).

_Optionally,_ you can mention a widely used, local card (> 50% market share for the entire region) that Metrodroid supports. For example:

> Reads information from some NFC smartcards for public transport, including Suica.

This can help people find Metrodroid, but should be advertised _carefully_:

* Only mention _transit_ cards.

* Only mention cards where you can _at least_ read balance information, and that the reader isn't marked as "beta". See the "Supported Cards" list in Metrodroid for details.

* Avoid mentioning MIFARE Classic cards. These cards are not readable by all devices, and generally require per-card keys which we do not distribute. This can be a frustrating experience for users!

* Do not mention CEPAS cards (Singapore). Not all Android devices can read them, and some cards are totally incompatible.

* Do not mention specific cards if the translation is used in many countries or regions (eg: English, French, Portuguese).  However, it would be acceptable to do this for regional dialects (eg: Portuguese (Portugal)), if no other condition would prohibit it.

Examples of cards that **can** be mentioned here:

* Suica (Japan) may be mentioned for Japanese, because Japan’s IC system is "Suica compatible", it is the largest system in Japan, and accepted on more than 50% of all networks.

Examples of cards that **should not** be mentioned here:

* Opal should not be mentioned here, because it can only be used in Sydney. There are other operators in other cities of Australia where Opal _cannot_ be used, and while it _is_ the largest system, it is less than 50% of all cards in the country.

* Opus should not be mentioned here, because it can only be used in Québec. There are other operators in Canada where OPUS cannot be used. Although `fr-CA` is most commonly used in Québec, French is an official language in all of Canada.

* Leap should not be mentioned here, because it is in beta. Once it is out of beta, it may be mentioned in Irish and English (Ireland), as it is the national system of Ireland.

* Amiibo, EMV and NDEF should not be mentioned here – they're not transit cards.

### Long description

The long description has a list of _every_ card Metrodroid supports, and if there are any special conditions needed to read it (such as requiring a device which supports MIFARE Classic, or requiring encryption keys) and some other caveats (eg: only the card number can be read).

It also has some disclaimers and tells you were to get the source code for the app.

Tips for the long description:

* This list of cards is in alphabetical order in English. You should sort this appropriately for your translation.

* You may promote any local cards (appropriate for the language or dialect) to the top of this list. If there are multiple local cards for the language, you can promote them all to the top, and then keep them in alphabetical order within that list.

  For example, an `fr` translation (French with no dialect specified) can put cards from Francophone countries and regions at the top. A `fr-FR` translation (French in France) can put just French cards at the top.

## Strings

**Source file:** [strings.xml][] (this contains lots of comments!)

This contains the translations for Metrodroid itself, and there are a _lot_ of strings.

Please use Metrodroid and scan some of your transit cards with it, as it will give you some idea of context, and which strings someone is likely to see.

Special topics:

* [Metrodroid's name](#metrodroids-name)
* [Company and brand names](#company-and-brand-names)
* [Agency or card-specific strings](#agency-or-card-specific-strings)
* [Translations for English dialects](#translations-for-english-dialects)

### Metrodroid's name

The string `app_name`, and several market strings contains the application name.  This needs to be used consistently across the app.

This name _must not_ be translated, but _may_ be [transliterated][] if the Latin alphabet is not widely used for app names in the language:

Language or script | Name
------------------ | ----------------
English            | Metrodroid
Latin script       | Metrodroid
Russian            | Метродроид
Cyrillic script    | (transliterate per national convention)
Japanese           | (transliterate per national convention)
Chinese            | (transliterate per national convention)
Korean             | (transliterate per national convention)
Hebrew             | מטרו-דרואיד

### Company and brand names

Company and brand names have a comment like:

* Translators: This is a company name.
* Translators: This is a ticketing system in ...

There may be an extra comment with the company name in the native (non-English) language, or a link to their website or Wikipedia page.

Generally speaking:

1. _Check for any specific translator note for the company._

   It could have contextual notes or references.

2. _Follow the company's style for your language._

   If the company does not have _any_ official, human-translated materials released in your language, then skip to the next rule.

   If the company translates or transliterates their name in materials released in your language (eg: their website, promotional materials), use that.  Otherwise, don't.

   Do not use this if the materials are the product of machine translation.

   _Example:_ [[Opal]] uses `澳宝卡 (Opal Card)` in their Simplified Chinese media (ie: both English and a transliteration).

3. _For company names with an official English name, use their English name._

   Generally, we'll enter their native name(s) in advance (outside of Weblate).

   If a company name does not have a translation or transliteration in your language, don't invent one.

   _Example:_ The Chinese company `复旦微电子集团` is named `Fudan Microelectronics` in English. In German, this should be `Fudan Microelectronics`, not `Fudan Mikroelektronik` (which only appears in machine translations).

4. _For company names with no official English name, but has an official name written in a Latin script, keep it when using a Latin script._

   _Example:_ The Italian company `Azienda Trasporti Milanesi` does not have an English name, and should not be literally translated (`Milan Transport Company`).

5. _For company names with no name in your script, just keep the original company name._

Goals and rationale for name choices:

* Consistency with existing use by the company
* Creating new names, translations or transliterations can lead to confusion -- this may be just nonsense for another reader
* Most company names have a version of their name in English or another language that uses a Latin script

### Agency or card-specific strings

These are prefixed with many things, like `clipper_`, `desfire_`, `felica_`, `opal_`, `suica_`, `szt_` or `card_note_`.  These are only used by one transit agency (eg: [[Clipper]]) or one card format (eg: DESFire).

_For historical reasons,_ many [[Suica / IC|IC (Japan)]] strings also appear in `felica_`.  They'll eventually move into `suica_`.

**Agency-specific strings** may contain references to things like fare structures in use in a single city.

It should contain some references indicating what the local name is, and what it means.  Some transit agencies publish multi-lingual guides for those who do not speak (one of) the primary language(s) of the region.

Where the local language is _not_ English, or an international audience might not be familiar with it, there should be references and/or pictures.

Some examples of agency specific strings and notes:

* **[[Clipper]]** (used in the San Francisco Bay Area, CA, USA) has notes in English, Spanish and Chinese:

  ```xml
  <!--
  Translators:

  This is a type of Clipper card that is available for people 65 years of age and over.

  Clipper translates the name as:
  - Spanish: "Adulto Major"
  - Chinese: "長者"

  English: https://www.clippercard.com/ClipperWeb/discounts/senior.do
  Spanish: https://docs.clippercard.com/brochures/es/clipper_seniormailinapp_SPANISH_01-11-16.pdf
  Chinese: https://docs.clippercard.com/brochures/zh/clipper_seniorapp_mailin_01-11-16_Trad%20Chinese.pdf
  -->
  <string name="clipper_ticket_type_senior">Senior</string>
  ```

* **[[Suica|IC (Japan)]]** (used in Japan) has terminology that would be unfamiliar to those who have not visited Japan, such as [Green Window (みどりの窓口) ticket offices][green-window].  Most of the information about this is only available in Japanese, so explanations and pictures have been added.

  ```xml
  <!--
  Translators:
  Japanese: 窓口端末(みどりの窓口)
  https://commons.wikimedia.org/wiki/File:Midori_no_Madoguchi.JPG
  https://ja.wikipedia.org/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB:Iwamizawast_01.jpg
  https://en.wikipedia.org/wiki/MARS_(ticket_reservation_system)

  This is a "full service" ticket office, counter or window where you can buy any type of
  train ticket. This includes long distance services. They are literally coloured green.

  みどりの窓口 (Midori no Madoguchi / The Green Window) is a trademark of JR East.
  -->
  <string name="felica_terminal_ticket_office_green">Ticket Office (Green Window)</string>
  ```

Some examples of where terminology could differ between agencies:

* the default ticket type might be "adult", "regular", or "full-fare"

* "student" tickets might be for a child (under 16 years of age) enrolled in primary or secondary school, or it might be for an adult studying full time in tertiary (university or technical college) education

* "light rail", "tram", "streetcar" or ["metro"](https://en.wikipedia.org/wiki/Muni_Metro)?

**Card-specific strings** are generally only used in "advanced" screens of Metrodroid, and might not be seen by many users.  These use vendor-specific terms, for example:

* ["page" refers to a page of memory on a storage device][page], rather than a [physical piece of paper][paper]
* "IDm" is used by FeliCa to mean "Manufacture ID" -- which is a hardware serial number in use by a single card

### Translations for English dialects

**Metrodroid's primary language is _British_ English**.  [This is different to _American_ English][ame].

The way that [Android 7 and later selects between dialects][a7rr] is problematic for English -- such that if _any_ translation is present for a single regional dialect (eg: `en-rUS`), it may be selected _before_ the default.

English dialect translations will **always** have low coverage percentages, because we only provide translations when:

* the spelling of the string differs between English dialects (eg: `colour` / `color`, `lorry` / `truck`)

* to simplify place names in non-American and non-British dialects (eg: `en`: `Sydney, Australia` becomes `en_AU`: `Sydney`)

> [!TIP]
> Do not provide English dialect translations for strings that are the same in *all* English dialects.

## For developers

### Compatibility locales

Metrodroid includes symlinks to improve compatibility with different versions of Android:

* `values-en` -> `values` (for better handling of English dialects)
* `values-he` -> `values-iw` (Hebrew)
* `values-id` -> `values-in` (Indonesian)

This means that these language codes will be identical.

### Activating new locales

To activate a new locale, it needs to be added to `build.gradle`.

### Station, route, line and agency names

Station names are stored in [MdST files][mdst], and collected in the [data folder][data] of Metrodroid's source repository. We try to use GTFS and other structured data direct from the transit agency wherever possible.

MdST files have very basic localisation:

1. `local_name`: This is used whenever the system language matches one configured in the MdST header.
2. `english_name`: This is used at all other times.

In future, this will be extended to support more than two languages and more complex preferences.  But this relies on high quality, multi-lingual data (which is rare!)

[railfans]: https://en.wikipedia.org/wiki/Railfan
[weblate]: https://hosted.weblate.org/engage/metrodroid/
[weblate-register]: https://hosted.weblate.org/accounts/register/
[market]: https://hosted.weblate.org/projects/metrodroid/market/
[market.xml]: https://github.com/micolous/metrodroid/blob/master/src/main/res/values/market.xml
[strings]: https://hosted.weblate.org/projects/metrodroid/strings/
[strings.xml]: https://github.com/micolous/metrodroid/blob/master/src/main/res/values/strings.xml
[page]: https://en.wikipedia.org/wiki/Page_(computer_memory)
[paper]: https://en.wikipedia.org/wiki/Paper_size
[a7rr]: https://developer.android.com/guide/topics/resources/multilingual-support.html#postN
[ame]: https://en.wikipedia.org/wiki/Comparison_of_American_and_British_English
[green-window]: https://en.wikipedia.org/wiki/MARS_(ticket_reservation_system)
[transliterated]: https://en.wikipedia.org/wiki/Transliteration
[play-listing]: https://support.google.com/googleplay/android-developer/answer/9859152?hl=en#store_listing&zippy=%2Cproduct-details
[market_strings.py]: https://github.com/micolous/metrodroid/blob/master/extra/market_strings.py
[issues]: https://github.com/metrodroid/metrodroid/issues
[mdst]: https://github.com/micolous/metrodroid/blob/master/extra/mdst/
[data]: https://github.com/micolous/metrodroid/blob/master/data/
