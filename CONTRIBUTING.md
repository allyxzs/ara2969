# Contributing to ARA 2969 — Home Guardian · Moving

Thanks for helping the Guardian keep new homes safe. Small, static, local-first.

## Ground rules
- **Local-first:** no accounts, tracking or network calls for user data; security notes stay in the browser.
- **Trilingual parity (i18n):** every string in English, Português (PT-BR) and Español (ES).
- **No build step:** `index.html` works directly or via GitHub Pages.
- **Accessible:** labeled controls, visible focus, contrast, keyboard-friendly.
- **Safety first:** never add features that encourage sharing codes, keys or away dates.

## Before you commit
1. Run:

   ```bash
   node tests/run.mjs
   ```

2. Switch EN → PT → ES; no untranslated labels.
3. Check locks, safety sweep and away-mode flows on a narrow viewport.
4. Update `CHANGELOG.md` and `docs/guide.md` (three languages) when behavior changes.

## Commits & PRs
Small imperative commits. PRs note languages touched and paste `node tests/run.mjs` output.
