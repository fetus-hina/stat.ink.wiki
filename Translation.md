TRANSLATION
===========

HOW TRANSLATION WORKS
---------------------

- stat.ink is developed by 相沢陽菜 *AIZAWA Hina*<sup>[?](https://en.wikipedia.org/wiki/Japanese_name#Japanese_names_in_English_and_other_Western_languages) [?](https://en.wikipedia.org/wiki/Romanization_of_Japanese)</sup>, who lives in Japan.
  The original texts are written in Japanese and English by the author.
- The source messages in the code are written in US English (`en-US`). Every translation is a mapping from the US English message to the translated one.
- The other languages are translated using AI (large language models). So they may contain mistranslations or unnatural expressions. Corrections by human speakers are very welcome.
- In-game terms such as weapons, stages and gear use the official translations by Nintendo wherever possible.
  For languages without an official localization of the game (e.g., Brazilian Portuguese), these proper nouns are intentionally left untranslated (shown in English).
- Texts that have not been translated yet (empty strings in the translation files) are shown in US English.
- The translation files are standard [Yii Framework 2 message files](https://www.yiiframework.com/doc/guide/2.0/en/tutorial-i18n). Messages use the [ICU message format](https://unicode-org.github.io/icu/userguide/format_parse/messages/), including placeholders (`{name}`) and plural forms (`{n, plural, ...}`).

TRANSLATION FILES
-----------------

The translation files are located in the `messages` directory. Each language/region has its own directory, and each file in it is a "category" (e.g., `app.php`, `weapon3.php`).

```
messages/
  ja/        # Japanese (the master catalog; see below)
  en-GB/     # British English
  de/        # German
  es/        # European Spanish (Spain)
  es-MX/     # Latin American Spanish
  fr/        # European French (France)
  fr-CA/     # Canadian French
  it/        # Italian
  ko/        # Korean
  nl/        # Dutch
  pt-BR/     # Brazilian Portuguese
  ru/        # Russian
  zh-CN/     # Simplified Chinese (People's Republic of China)
  zh-TW/     # Traditional Chinese (Taiwan, Hong Kong, Macau)
```

- The Japanese catalog (`messages/ja`) is the master. The author adds new messages to it, and the same keys are copied to the other languages with empty translations.
  You don't need to (and shouldn't) add or remove keys by yourself; just fill in or fix the translations.
- The website uses layered translation. For example, if a user views the website in Canadian French, the website refers to the files in the following order: `fr-CA`, `fr`, (US English source).
  So the regional directories (`en-GB`, `es-MX`, `fr-CA`) contain only the differences from their base language. If a message is the same as in the base language, leave it as an empty string.
- The main country of use of the language is represented by the language code only (except English and Chinese). For example:

    - Spanish (Spain) `es-ES` : use `es`
    - French (France) `fr-FR` : use `fr`
    - German (Germany) `de-DE` : use `de`

    And in other regions, it's represented by the language code and the region code. For example:

    - Spanish (Latin America) : use `es-MX` (the code of Mexico, for technical reasons)
    - French (Canada) : use `fr-CA`

    English is exceptional because the source language is `en-US`.

    - English (US) `en-US` : no translation files (the source messages are used as is)
    - English (UK) `en-GB` : use `en-GB`

    About Chinese, the region codes are not omitted (i.e., the directory `zh` doesn't exist).

    - Chinese (PRC, Simplified 简体) `zh-CN` : use `zh-CN`
    - Chinese (Taiwan/Hong Kong/Macau, Traditional 繁體) `zh-TW` : use `zh-TW`

    I know that I should essentially be using `zh-Hans` or `zh-Hant`.
    However, I decided to use `zh-CN` and `zh-TW` for compatibility with many libraries.
    Please let me know if I should split the translation between Taiwan and Hong Kong. If so, I would create `zh-HK`.

    These rules are only for technical reasons. There is no political intention.
    i.e., the rules don't mean that the version of the language used in any region is superior, nor do they mean what is an independent country.

EDITING RULES
-------------

- The files are in PHP format. Each line looks like:

    ```php
    'Source message in US English' => 'Translated message',
    ```

    Don't change the left side (the source message). Edit only the right side.
- If the translation contains a single quotation mark or a backslash, escape it like `\'` or `\\`.
- Keep the placeholders (e.g., `{name}`, `{0}`) as they are. Don't translate the names inside the braces.
- For plural messages (`{n, plural, one{...} other{...}}`), use the plural categories required by your language (e.g., `few`, `many` for Russian). See the [CLDR plural rules](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html).
- For in-game terms, please use the official names used in the game in your language.

If you can run the application locally, `./yii i18n/check-keys` checks that the messages are valid ICU messages and keep the placeholders of the source messages.

REQUEST A NEW LANGUAGE/REGION
-----------------------------

Please open [an issue](https://github.com/fetus-hina/stat.ink/issues). The author will create the files.

FIX A TRANSLATION
-----------------

### Report it (the easiest way)

1. Create an account on GitHub if you haven't yet
2. Open [the issue page](https://github.com/fetus-hina/stat.ink/issues) and click the "New issue" button
3. Fill the form and submit it

    Please write these things:

      - Target language (and region) like "French (France)" or "French (Canada)"
      - The URL where the wrong sentence is displayed
      - The current wrong sentence
      - The new correct sentence

### Edit on GitHub (for Git beginners)

1. Create an account on GitHub if you haven't yet
2. Open [the `messages` directory](https://github.com/fetus-hina/stat.ink/tree/dev/messages) on the `dev` branch, and then the directory of your language
3. Open the file to edit (e.g., `weapon3.php`) and click the pen icon ("Edit this file")
    GitHub will ask you to fork the repository; follow the instructions
4. Edit the file (see "EDITING RULES" above)
5. Click "Commit changes...", and then "Propose changes"
6. Create a pull request to the `dev` branch

### Edit locally (normal way)

1. Fork [the repository](https://github.com/fetus-hina/stat.ink) on GitHub
2. Clone your fork: `git clone git@github.com:youraccount/stat.ink.git`
3. Create a new branch from `dev`: `git switch -c french-patch-1 origin/dev`
4. Edit the files in the `messages` directory
5. Commit the files: `git add <edited files>` and `git commit`
6. Push it to your fork: `git push origin french-patch-1`
7. Create a pull request to the `dev` branch on GitHub
