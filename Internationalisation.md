# Internationalisation (i18n)

dbv uses **react-i18next** and currently ships with **18** language files.

## Supported languages

| Code | Language |
|---|---|
| `en` | English |
| `de` | German |
| `fr` | French |
| `da` | Danish |
| `nl` | Dutch |
| `es` | Spanish |
| `it` | Italian |
| `pt` | Portuguese |
| `ar` | Arabic |
| `el` | Greek |
| `hi` | Hindi |
| `ja` | Japanese |
| `ko` | Korean |
| `pl` | Polish |
| `ru` | Russian |
| `uk` | Ukrainian |
| `ur` | Urdu |
| `zh-CN` | Simplified Chinese |

## How it works

- The initial language is detected from `navigator.language`
- The selected language is stored in `localStorage` under `dbv-language`
- The language selector appears on the login screen and in the main app header

## Adding a language

1. Copy `frontend/src/locales/en.json` to `frontend/src/locales/<code>.json`
2. Translate all values without changing the keys
3. Register the locale in `frontend/src/i18n.ts`
4. Add it to the `LANGUAGES` export
5. Run the frontend build

## Key files

| File | Purpose |
|---|---|
| `frontend/src/i18n.ts` | i18next configuration and language list |
| `frontend/src/locales/*.json` | Translation resources |
