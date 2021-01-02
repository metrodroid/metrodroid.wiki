[![Translation status](https://hosted.weblate.org/widgets/metrodroid/-/svg-badge.svg)][weblate] 

Thanks for your interest in translating Metrodroid!

[Metrodroid uses Weblate to manage translations.][weblate]  In order to submit translations with Weblate, you'll need to [sign up for a Weblate account][weblate-register] -- this supports OAuth (third-party registration) with multiple services (including GitHub!)

The source files contain many contextual comments.  If you have any questions, please open an issue on GitHub, and we can help to figure this out.

There are two key rules for translating:

1. **Do not submit machine translations.**  Most machine translation services expressly prohibit use in this way, and this generally results in a poor quality translation.

2. **Do not update the source text through Weblate.**  Please submit a pull request through GitHub instead.

The translations are divided into two components (sections):

* [Market][] ([market.xml][]): These are what is submitted to the Google Play Store.

* [Strings][] ([strings.xml][]): These are strings that Metrodroid itself uses.

These are explained in detail below.  There is also [some guidance for developers](#for-developers).

## Market (Google Play Store)

**Source file:** [market.xml][] (this contains lots of comments!)

This will get updates of what the _next_ version has, before it is actually released.  The intent is that translation will be done sometime _before_ the next release is actually cut, and then when the release cut (and pushed to production), the translated strings are ready to go!

The [market.xml][] file contains lots of comments describing different limitations of the Play Store, and how I'd like translators to approach these strings.

To submit a translation to the Google Play store, these strings _must_ be translated at minimum:

1. `market_title` (see also [Metrodroid's name](#metrodroids-name))
2. `market_short_desc`
3. `market_long_desc` (this changes whenever there is a new card)
4. `market_changelog_generic`

There are other `market_changelog_${number}` strings here -- only translate whatever the **highest** number is.  Don't bother translating the others, as I normally don't update _old_ releases.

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

   This may have reference or context that is helpful.

2. _Follow the company's style for your language._

   If the company does not have _any_ official materials released in your language, then skip to the next rule.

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

The way that [Android 7 and later selects between dialects][a7rr] is problematic for English -- such that if _any_ translation is present for only regional dialect (eg: `en-rUS`), it may be selected _before_ the default.

To reduce the risk of this issue:

* _only_ translate strings that differ between English dialects

* at least both `en_rUK` and `en_rUS` need to be entered for every string that differs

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

Station names are stored in MdST files (see `extra/mdst/` in the source tree).  The level of localisation on them is very basic, and designates two translations:

1. `local_name`: This is used whenever the system language matches one configured in the MdST header.
2. `english_name`: This is used at all other times.

In future, this will be extended to support more than two languages and more complex preferences.  But this relies on high quality, multi-lingual data availability (which is rare!)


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