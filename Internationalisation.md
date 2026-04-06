# Internationalisation (i18n)

The UI is fully localised using **react-i18next**.

## Supported languages

| Code | Language | Flag |
|---|---|---|
| `en` | English (US) | 🇺🇸 |
| `de` | Deutsch | 🇩🇪 |
| `fr` | Français | 🇫🇷 |
| `da` | Dansk | 🇩🇰 |
| `nl` | Nederlands | 🇳🇱 |
| `es` | Español | 🇪🇸 |
| `it` | Italiano | 🇮🇹 |
| `pt` | Português | 🇧🇷 |
| `ar` | العربية | 🇸🇦 |
| `hi` | हिन्दी | 🇮🇳 |
| `ja` | 日本語 | 🇯🇵 |
| `zh-CN` | 中文 (Simplified) | 🇨🇳 |
| `el` | Ελληνικά | 🇬🇷 |
| `ko` | 한국어 | 🇰🇷 |
| `pl` | Polski | 🇵🇱 |
| `ru` | Русский | 🇷🇺 |
| `uk` | Українська | 🇺🇦 |
| `ur` | اردو | 🇵🇰 |

## How it works

- Language is **auto-detected** from the browser's `navigator.language` on first visit
- Selected language is **persisted** in `localStorage` under key `dbv-language`
- Falls back to **English** for any missing translation key
- The `LanguageSelector` dropdown appears on the Login card and in the BrowserPage header

## Adding a new language

1. Copy `frontend/src/locales/en.json` to `frontend/src/locales/<code>.json`
2. Translate all values (keep all keys identical)
3. Open `frontend/src/i18n.ts`:
   - Add `import xx from './locales/xx.json';`
   - Add `{ code: 'xx', label: 'Language name', flag: '🏳️' }` to `LANGUAGES`
   - Add `xx: { translation: xx }` to the `resources` object
4. Run `npm run build` to verify
5. Open a PR

## Key files

| File | Purpose |
|---|---|
| `frontend/src/i18n.ts` | i18next config, `LANGUAGES` array, resource map |
| `frontend/src/locales/en.json` | Base English translations — source of truth |
| `frontend/src/locales/<code>.json` | Per-language translation files |
| `frontend/src/components/LanguageSelector.tsx` | Flag + name dropdown |
