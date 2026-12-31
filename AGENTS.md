# AGENTS.md — virt-manager-macos

Unofficial packaging + end-to-end verification for running **virt-manager
natively on Apple Silicon macOS** (arm64, Quartz GTK 3, no X11/Rosetta) —
Homebrew-packaged, source build, and a self-contained `.app`. Published under
GitHub Releases.

**Repo class: Public.** Shell/Python packaging scripts + CI on macOS arm64
runners; **macOS-only** — cannot be executed or fully verified on Linux.

## Commands

Run on an Apple Silicon Mac (or the macOS CI runners); operations are
documented in README.md and VERIFICATION.md:

```bash
# Homebrew path
brew bundle                                   # Brewfile: virt-manager stack
brew install virt-manager

# Source path (upstream master)
bash scripts/install-deps-macos.sh            # installs deps, selects a python, installs requests
scripts/check-bindings.py                     # report GI bindings available
"$(brew --prefix)/bin/python3" virt-manager/virt-manager --connect test:///default

# Self-contained app bundle
bash scripts/make-app-bundle.sh               # thin .app launcher (Homebrew install)
python3 scripts/macos-bundle.py               # self-contained .app (bundles Python/GTK/dylibs)
bash scripts/smoke-test-macos.sh              # GUI launch smoke test (used by CI)
```

## Project structure

- `scripts/` — `install-deps-macos.sh`, `check-bindings.py`,
  `smoke-test-macos.sh`, `make-app-bundle.sh`, `macos-bundle.py`
- `patches/` — upstream patches/notes (`patches/README.md`)
- `packaging/` — bundle metadata (name, versions, Info.plist inputs)
- `Brewfile` — same deps as the install script, for `brew bundle`
- `VERIFICATION.md` — evidence and verification matrix for each release
- `.github/workflows/verify-macos.yml` — CI matrix on macOS 15 + macOS 26 arm64 runners

## Testing

- CI: `verify-macos.yml` runs on arm64 macOS runners across packaged
  (Homebrew), upstream-master, and self-contained-bundle paths — checks
  `smoke-test-macos.sh` (main loop stays alive, VM window opens, OSDB loads,
  output visible), plus the bundle-launched-with-Homebrew-hidden regression.
- On this Linux host none of these commands are runnable: treat CI runs on
  macOS as the test suite. Do not mark a macOS change verified without a green
  arm64 CI run or an explicit tested-on-Mac note.

## Conventions

- Keep bundle identifier/name and release asset naming stable
  (`virt-manager-macos-arm64.zip`, `Virtual Machine Manager.app`).
- Release flow: update version/metadata, update `VERIFICATION.md` with real
  evidence, tag `vX.Y.Z` (currently `v1.0.2` semantics),
  publish GitHub release with `virt-manager-macos-arm64.zip`.
- Scripts must remain idempotent and print what they do; never require sudo
  unless documented; don't silently install into `/Applications` from scripts
  unless the README says so.
- No PII: no personal emails, machines, signing identities or paths; bundle
  identity stays neutral.

## Git workflow

- `main` is the source of truth; check `git status --short` and
  `git log @{u}..HEAD`; no force-push. Release identity:
  `jakepi-bot <jakepi-bot@users.noreply.github.com>`.

## Boundaries

- ✅ Always: update `VERIFICATION.md` with actual run evidence; keep CI matrix
  covering all three paths; preserve upstream attribution/licences.
- ⚠️ Ask first: changing the bundling strategy, pinning a different
  virt-manager/GTK version, adding signing/notarization, or changing CI runner
  matrix.
- 🚫 Never: commit credentials, signing certificates, personal hostnames/IPs,
  or claim a build/verification that was not run on macOS arm64.

## Gotchas

- Everything is arm64/Apple Silicon-specific (Homebrew `/opt/homebrew`); do not
  add Intel assumptions or X11 fallbacks.
- The self-contained bundle must launch with Homebrew hidden — CI has a
  dedicated regression for that; a working local dev run does not prove it.
- The prebuilt app is ad-hoc signed: first launch needs right-click → Open.
