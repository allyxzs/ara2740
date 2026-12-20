# Contributing to ARA 2740 — Tracker · Butterflies

Thank you for improving this local-first, trilingual butterfly tracker.

## Ground rules
- **Local-first:** no accounts, trackers, remote fonts or network calls for core features. Records stay in the browser until the user exports them.
- **i18n parity:** every user-facing string must exist in English, Português (pt-BR) and Español. Update `README.md`, `README.pt-BR.md` and `README.es.md` together when behaviour changes.
- **Wildlife ethics:** never add features that encourage handling, collecting or disturbing butterflies, or publishing precise locations of rare species.
- **Accessibility:** keep keyboard focus visible, labels explicit and colour contrast sufficient in all three languages.

## Development
Open `index.html` directly in a browser — there is no build step. Keep the page self-contained and dependency-free.

## Tests
Run the test suite before every pull request:

```sh
node tests/run.mjs
```

Add or update checks in `tests/run.mjs` when you change structure, language keys or required files. CI runs the same command on push and pull requests.

## Pull requests
Describe the tracker workflow you changed, list the languages you verified, paste the test output, and note any effect on exported records. Small, focused commits are preferred.

## Português
Mantenha o projeto local-first, paridade EN/PT/ES, ética com borboletas e execute `node tests/run.mjs` antes de enviar.

## Español
Mantenga el proyecto local-first, paridad EN/PT/ES, ética con mariposas y ejecute `node tests/run.mjs` antes de enviar.
