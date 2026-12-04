# Translating TachyonCI

## Current status

TachyonCI embeds English, Arabic, German, Spanish, French, and Italian locale JSON
files in `src/common/i18n/locales/`. The shared package provides language
normalization, translated-message lookup, plural formatting, text direction,
and locale metadata. The server selects a language from `?lang=`, the accepted
`lang` preference cookie, then `Accept-Language`, and serves embedded locale
documents at `/locales/{language}.json`. The Preferences page offers the
embedded locales when preference cookies are accepted.

Localization is still partial. Most server-rendered pages, CLI and agent
messages, API responses, email content, and JavaScript do not yet use the
translation catalog. Locale key parity currently checks that the six JSON
files match one another; it does not verify that every user-facing string in
the application has a catalog key. Do not treat a listed locale as complete
application-wide translation coverage.

## Locale files

English (`en.json`) is the source catalog. Locale files use lowercase language
codes and identical nested keys. Preserve interpolation variables exactly,
including braces and names. Keep product names, protocol names, code, paths,
configuration keys, URLs, and literal values users enter untranslated.

Each locale has metadata for its code, English name, native name, text
direction, plural categories, and catalog version. Use the CLDR plural
categories for that language. The runtime embeds `locales/*.json` into every
binary that imports `src/common/i18n`; no locale file is read from the host at
runtime.

To add or edit a locale:

1. Update `en.json` first when adding a message key.
2. Add the corresponding key and translated value to every other locale file.
3. Preserve every interpolation variable and plural category.
4. Update locale metadata and the runtime registry behavior when adding a new
   language.
5. Run `make test`; `TestLocalesFS` and `TestKeyConsistency` validate embedded
   locales, metadata, message keys, and interpolation variables.
6. Check right-to-left layout and narrow viewports when changing translated UI.

## Glossary

| English term | Meaning |
|--------------|---------|
| Token | An authentication credential presented to the API |
| Build | One execution of a project's pipeline |
| Node | A machine registered to execute build work |
| Revoke | Invalidate an existing credential or access grant |
| Preferences | Browser-level appearance and language settings |

## Review and credit

Review translations for meaning, register, plural rules, placeholders, and
layout. Native-speaker review is welcome. Record translator credit in locale
metadata and here after the contribution is accepted.
