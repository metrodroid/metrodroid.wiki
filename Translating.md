[![Translation status](https://hosted.weblate.org/widgets/metrodroid/-/svg-badge.svg)][weblate] 

Thanks for your interest in translating Metrodroid!

[Metrodroid uses Weblate to manage translations.][weblate]  In order to submit translations with Weblate, you'll need to [sign up for a Weblate account][weblate-register] -- this supports OAuth (third-party registration) with multiple services (including GitHub!)

The source files contain many contextual comments.  If you have any questions, please open an issue on GitHub, and we can help to figure this out.

**Do not submit machine translations.**  Most services expressly prohibit use in this way, and this generally results in a poor quality translation.

The translations are divided into two components (sections):

* [Market][] ([market.xml][]): These are what is submitted to the Google Play Store.
* [Strings][] ([strings.xml][]): These are strings that Metrodroid itself uses.

These are explained in detail below:

## Market (Google Play Store)

**Source file:** [market.xml][] (this contains lots of comments!)

This will get updates of what the _next_ version has, before it is actually released.  The intent is that translation will be done sometime _before_ the next release is actually cut, and then when the release cut (and pushed), the translated strings are ready to go!

The [market.xml][] file contains lots of comments describing different limitations of the Play Store, and how I'd like translators to approach these strings.

The most important strings here are:

1. `market_title`
2. `market_short_desc`
3. `market_long_desc` (this changes whenever there is a new card)
4. `market_changelog_generic`

These are the minimum of what I need to add a language on the Play Store.

There are other `market_changelog_${number}` strings here -- only translate whatever the **highest** number is.  Don't bother translating the others, as I normally don't update _old_ releases.

## Strings

**Source file:** [strings.xml][] (this contains lots of comments!)

This contains the translations for Metrodroid itself, and there are a _lot_ of strings.

I'd strongly recommend before starting that you use Metrodroid, as it will give you some idea about the context of these strings and which ones someone is likely to see.

### Agency or card-specific strings

These are prefixed with many things, like `clipper_`, `desfire_`, `felica_`, `opal_`, `suica_`, `szt_` or `card_note_`.  These are only used by one transit agency (eg: [[Clipper]]) or one card format (eg: DESFire).

_For historical reasons,_ many [[Suica / IC|IC (Japan)]] strings also appear in `felica_`.  They'll eventually move into `suica_`.

**Agency-specific strings** may contain references to things like fare structures in use in a single city.

It should contain some references indicating what the local name is, for example:

* [[Clipper]] has notes in English and Spanish
* [[Suica|IC (Japan)]] will have notes in Japanese

Where the local language is _not_ English, or an international audience might not be familiar with it, I'll try to include references with pictures.

The goal is to use terms the same way the agency would.  For example:

* the default ticket type might be "adult", "regular", or "full-fare"

* "student" tickets might be for a child (under 16 years of age) enrolled in primary or secondary school, or it might be for an adult studying full time in tertiary (university or technical college) education

Some transit agencies publish multi-lingual guides for those who do not speak (one of) the primary language(s) of the region.

**Card-specific strings** are generally only used in "advanced" screens of Metrodroid, and might not be seen by many users.  These use vendor-specific terms, for example:

* ["page" refers to a page of memory on a storage device][page], rather than a [physical piece of paper][paper]
* "IDm" is used by FeliCa to mean "Manufacture ID" -- which is a hardware serial number in use by a single card

## Translations for English dialects

Metrodroid's primary language is _British_ English.  [This is different to _American_ English][ame].

The way that [Android 7 and later selects between dialects][a7rr] is problematic for English -- such that if _any_ translation is present for only regional dialect (eg: `en-rUS`), it may be selected _before_ the default.

To reduce the risk of this issue:

* _only_ translate strings that differ between English dialects

* at least both `en_rUK` and `en_rUS` need to be entered for every string that differs

## Compatibility locales

Metrodroid includes symlinks to improve compatibility with different versions of Android:

* `values-en` -> `values` (for better handling of English dialects)
* `values-he` -> `values-iw` (Hebrew)
* `values-id` -> `values-in` (Indonesian)

This means that these language codes will be identical.

## Activating new locales

To activate a new locale, it needs to be added to `build.gradle`.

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