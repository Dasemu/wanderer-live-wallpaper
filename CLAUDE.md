# CLAUDE.md

## Overview
Android live wallpaper (Kotlin, minSdk 29) inspired by Friedrich's "Wanderer above the Sea of Fog".
OpenGL ES 3.0 shaders render sky, sun/moon, stars and fog; the foreground is layered PNG art.

## Commands
- Build debug APK: `./gradlew assembleDebug` (output: `app/build/outputs/apk/debug/`)
- Test: `./gradlew testDebugUnitTest`
- Lint: `./gradlew lintDebug`
- Install on device: `./gradlew installDebug`

## Architecture
See `docs/architecture.md`.

## Conventions
- Version lives in the root `VERSION` file (bumped automatically by `.github/workflows/version.yml`, never by hand).

## Workflow quirks
- Local JDK is 25: Gradle must be 9.1+ to run on it. CI uses JDK 21.

## Deployment
Not distributed through a store yet; the debug APK attached to each GitHub release is the deliverable.

## Git workflow

```
feat/* ─┐
fix/*  ─┴─► development ──(release PR)──► main
                            hotfix/* ───► main
```

- `main` holds released code; `development` is the integration branch and the default branch.
  Both are protected: no deletion, no force push, no direct commits. Changes land only through
  PRs with green CI.
- New work: branch from `development` as `feat/<topic>` or `fix/<topic>` and open the PR against
  `development`. This also applies to Claude Code worktrees and cloud sessions: never use
  `claude/*` or other prefixes, and never target `main` from a feature branch.
- Urgent production fix: branch from `main` as `hotfix/<topic>` and open the PR against `main`.
  CI merges `main` back into `development` afterwards.
- Release: PR from `development` to `main`, merged with a merge commit (no squash or rebase).
- Head branches are deleted automatically after the merge.
- CI (`.github/workflows/ci.yml`, job `ci`) runs lint, tests and build on every push to every
  branch and on every PR. It must pass before merging.
- Versioning is automatic (`.github/workflows/version.yml`), `X.Y.Z` starting at `1.0.0`:
  a merge into `development` bumps Z; `development` → `main` bumps Y and resets Z; `hotfix/*` →
  `main` bumps Z. Every bump on `main` is tagged `vX.Y.Z`. X is only bumped by hand, in a PR that
  edits the files listed in `.github/version-files`. Never change the version otherwise, and leave
  `version-bot` commits alone.
- Packages: `.github/workflows/release.yml` builds the debug APK on every `vX.Y.Z` tag (every merge into `main`) and attaches it to the release.

## Gotchas
