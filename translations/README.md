# Translation guide

SenseBar is available in 11 languages. Thank you for helping make each one accurate and natural.

## Supported languages

| Code | Language |
| --- | --- |
| `en` | English (source language) |
| `vi` | Vietnamese (Tiếng Việt) |
| `zh-Hans` | Simplified Chinese (简体中文) |
| `zh-Hant` | Traditional Chinese (繁體中文) |
| `ja` | Japanese (日本語) |
| `ko` | Korean (한국어) |
| `de` | German (Deutsch) |
| `fr` | French (Français) |
| `es` | Spanish (Español) |
| `pt-BR` | Portuguese, Brazil (Português do Brasil) |
| `it` | Italian (Italiano) |

## Choose how to help

| You want to… | What to do |
| --- | --- |
| Fix a few phrases | Open a [Translation fix](https://github.com/Ngochiendev/SenseBar-Community/issues/new?template=translation.yml) issue. No files needed. |
| Review or improve a whole language | [Tell us in Discussions](#work-on-a-whole-language), then edit the files and open a pull request. |
| Add a new language | [Tell us in Discussions](#work-on-a-whole-language) and name the language. |

### Fix a few phrases

This is the fastest way to help. In the issue, include:

- Where the text appears in the app.
- The current text, exactly as shown. A screenshot helps.
- Your suggested text, and why it is better.

Accepted fixes are added to the app and appear in the next release.

### Work on a whole language

The files for every language are in this folder, in `translations/<code>/`.

1. Open a discussion in the [Translations](https://github.com/Ngochiendev/SenseBar-Community/discussions/categories/translations) category. Tell us the language, what you plan to change, and your experience with that language.
2. Wait for a reply, so two people do not work on the same language at the same time. If someone is already working on it, you will be asked to work together.
3. Fork this repository, edit the files, and open a pull request.

For a new language, the maintainer first adds a folder with the English text for you to translate.

## Translation files

Each language folder contains two files. The `en` folder is always included, so you can compare with the English source text:

- `Localizable.strings`: most of the text in the app.
- `Localizable.stringsdict`: text that changes with a number, such as "1 file" and "2 files".

Each line in `Localizable.strings` has a key on the left and the text on the right:

```
"menuQuit" = "Quit SenseBar";
```

## Rules

1. **Change only the text on the right.** Never change the key on the left.
2. **Keep every placeholder.** Placeholders such as `%@`, `%d`, `%ld`, and `%1$@` are replaced by real values in the app. Keep each one. You may change the order of numbered placeholders, such as `%1$@` and `%2$@`, if your grammar needs it.
3. **Keep the quotes and the semicolon.** Each line must end with `";`. To use a double quote inside the text, write `\"`.
4. **Keep it short.** Many labels appear in small buttons or in the notch. Try to keep your text about as long as the English text.
5. **Use macOS terms.** Use the same words macOS uses in your language, for example for System Settings, Accessibility, and Screen Recording.
6. **Keep the app name.** Do not translate "SenseBar". For feature names such as Dynamic Island, use the term already used in your language's files.
7. **Be consistent.** Translate the same English term the same way everywhere.

## Review process

The maintainer reviews each pull request and may ask a native speaker to check it. Accepted changes are added to the app and appear in the next release.

When a pull request is accepted, it is merged here, and the maintainer copies the changes into the app. The files in this repository are then refreshed for each new release, so they always match the latest version of the app.

## Pull requests outside this process

If you open a pull request without telling us first, or with translations in another form, it is still read. Phrases that can be used are copied into the app. To avoid duplicated work, please tell us in Discussions first.

## Credit

Translators are credited in the release notes if they ask for it. Say so in your discussion, issue, or pull request.

By contributing, you agree to the [contribution terms](../CONTRIBUTING.md#contribution-terms).
