---
name: mukt
description: Maintain and verify MUKT, a collection of open Agent Skills (Rust stdlib utilities and Markdown workflows), reproducible ZIP downloads, checksums, and standalone offline apps.
license: MIT
---

# MUKT (`mukt`)

Guidance for ChatGPT and compatible coding agents working in `favstarhype-gif/mukt` (default branch: `main`).

## Repository map

- `skills/`: Open skills including `flight-hunter`, `live-flight-hunter`, `nodo`, `knotmemo`, `research-founder-wiki`, `startup-naming-hunter`, and `maintain-open-core`.
- `apps/`: Five standalone offline app sources (`album-shelf`, `founder-atlas`, `freedom-grants`, `knotmemo`, `knotmemo-chat`, `nodo`, `nodo-chat`), `apps/downloads/`, and `apps/SHA256SUMS`.
- `design/`: Forever Design System web assets (`forever.css`, `ubuntu.css`, `Ubuntu-B.ttf`, `Ubuntu-R.ttf`, `catalogue.html`).
- `downloads/` and `SHA256SUMS`: Reproducible skill ZIP archives and digests.
- `tools/`: `build-apps.sh`, `build_apps.py`, `credits.py`.
- `credits.json`, `CREDITS.md`, `LICENSE`, `README.md`.

## Rebuild and verification commands

```sh
sh tools/build-apps.sh                     # pack skills, build apps, update checksums
python3 -m unittest discover -s tests      # run Python tests last
sha256sum -c SHA256SUMS                    # verify release digests
```

Rust standard-library tests (no registry downloads required; reference build used Rust 1.100.1):

```sh
for f in skills/flight-hunter/scripts/compare.rs skills/nodo/scripts/contacts.rs skills/maintain-open-core/scripts/package.rs
do
  rustc --edition=2021 -Dwarnings --test "$f" -o /tmp/mukt-test
  /tmp/mukt-test
done
```

## Rules and guardrails

1. Keep edits focused and use synthetic fixtures only. Never include personal data, credentials, or deployment settings.
2. Update tests, manifests, archives, and checksums together whenever a skill or app changes.
3. Do not release if the rebuild test is skipped due to a missing Rust toolchain. Note that chat adapter tests require Erlang/OTP 27+.
4. Respect domain constraints: NODO is fictional-only, flight calculations expect whole-party INR cash in TSV, and skills are not legal, tax, or financial advice.
5. Keep self-hosted Ubuntu fonts and MIT notices intact.
6. Prose style: short sentences, no long dashes, no emojis, British spelling.

## Output expectations

- List modified skills, apps, manifests, and whether `tools/build-apps.sh`, checksums, Rust tests, and Python tests passed or were skipped.
- Flag any skipped test explicitly as a release blocker.
