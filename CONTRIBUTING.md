# Contributing to ARA 2805 — Historian · Empires

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** the page must work from `index.html` with no account, build step, tracking or required network calls. User notes stay on the device unless explicitly exported.
- **i18n parity:** every user-facing string, prompt example and guide section must exist in English, Portuguese (pt-BR) and Spanish with the same meaning, dates and names. Do not add a feature in one language only.
- **Evidence first:** historical claims should name period, place and source type; mark disputed dates and biased sources instead of hiding uncertainty.
- **Accessibility:** keep keyboard navigation, visible focus, sufficient contrast and readable zoom behavior.

## Before you commit
1. Open `index.html` locally and check EN, PT and ES.
2. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

3. If you changed documentation, update `docs/guide.md` and `examples/scenarios.md` in all three languages.
4. Keep commits small and specific, for example `Add Han frontier scenario` or `Fix PT timeline labels`.

## Content guidance for the Historian role
Prefer comparisons on one clear axis (taxation, succession, frontier administration, trade, religion or language policy), separate primary evidence from later chronicles, and include regional voices where sources allow.
