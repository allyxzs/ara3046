# Contributing to ARA 3046 — Storyteller · Imaginary Islands

Thanks for helping the Storyteller tell better tales. This is a small, local-first, trilingual (EN/PT/ES) project: one `index.html`, no build step, no server, no tracking.

## Ground rules
- **Local-first, always.** No network calls, analytics, accounts, or remote models.
- **i18n parity.** Every user-facing string and story fragment must exist in English, Portuguese (pt-BR), and Spanish (es) in the same pull request. A missing translation is a bug, not a follow-up.
- **Single file.** The agent ships as one `index.html` so it works offline and on GitHub Pages without a build.
- **Story craft.** Concrete magic, a turn rather than a twist, and endings that close on an image.

## Before you open a pull request
1. Open `index.html` locally and try your change in all three languages.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It must pass with no failures. CI runs the same command on every push and pull request.
3. If you touched strings, grep for the key in EN, PT, and ES to confirm parity.
4. Keep commits small and descriptive (for example, `Add Spanish tale prompts`).

## Reporting issues
Include the language, the seed sentence you started from, the tale you got, and where the turn felt flat. Exported fragments help more than screenshots.

## Code style
Plain HTML/CSS/JS, no dependencies. Match existing formatting, keep functions small, and comment the *why* of narrative choices.
