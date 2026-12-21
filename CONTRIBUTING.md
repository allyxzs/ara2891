# Contributing to ARA 2891 — Archaeologist · Old Photography

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** `index.html` must work offline in a browser, with no account, server, tracking or required network calls. Notes, contexts and images stay on the device.
- **Context before objects:** archaeological guidance must record container, order, neighbours and condition before moving or cleaning photographs, plates or albums.
- **Evidence and uncertainty:** separate observation from inference, name survival bias, and rank hypotheses instead of presenting one story as fact.
- **i18n parity:** every user-facing string, guide section and scenario summary must exist in English, Portuguese (pt-BR) and Spanish with equivalent meaning. Update `README.md`, `README.pt-BR.md` and `README.es.md` together.

## Before you commit
1. Open `index.html` locally and check the Archaeologist workflows in EN, PT and ES.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Confirm required files exist: `index.html`, the three READMEs, `docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`, `CHANGELOG.md` and `LICENSE`.
4. Keep commits small and specific, e.g. `Add album stratigraphy checklist`.

## Content guidelines
- Prefer specific material knowledge: glass plates, tintypes, albumen and gelatin silver prints, lantern slides, mounts, envelopes, glue marks and studio assemblages.
- Never recommend destructive cleaning or separating an object from its context without a record.
- Do not add copyrighted photograph collections or private find locations; describe sources in general terms.
- Treat sensitive photographed material with dignity and legal care.

## Pull requests
Describe what changed, which languages were updated, and the output of `node tests/run.mjs`. Screenshots are welcome for interface changes, but never include private photographs or sensitive site details without permission.
