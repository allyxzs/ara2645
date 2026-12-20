# Contributing to ARA 2645 — Mountaineer · Caves

Obrigado por contribuir! Thanks for contributing! ¡Gracias por contribuir!

## Principles
- **Local-first:** the agent page must work offline from `index.html`, with no account, tracking or required network calls. User notes stay on the device.
- **Trilingual parity (i18n):** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. When you change one language, update `README.md`, `README.pt-BR.md`, `README.es.md` and the in-page strings in the same pull request.
- **Cave safety and conservation:** content for the Mountaineer role must never encourage entering flood-prone caves in rain, touching speleothems, or disturbing bat colonies.

## Development
1. Open `index.html` in a browser to try changes locally.
2. Run the checks before committing:

   ```sh
   node tests/run.mjs
   ```

3. The CI workflow runs the same command on every push and pull request; the Pages workflow deploys the static site from `main`.

## Pull requests
- Keep commits focused and describe the change in the commit message.
- Update `CHANGELOG.md` for user-visible changes.
- Do not add dependencies, build steps or external assets without discussion — the banner in `docs/banner.svg` and the single-file page are intentional.
