# AI Agent Developer Handbook (`AGENTS.md`)

Welcome, agent! This document defines the maintenance constitution, update runbooks, and quality standards for the `dart-sdk-skills` repository.

---

## 🎯 Repository Purpose

This repository provides authoritative, version-by-version agent skills for both the **Dart SDK** and the **Flutter SDK**:
1. `skills/dart-sdk-changelog`: Language features, core library APIs, `minSdk` verification, experimental flags, macros/augmentations, and legacy Dart modernization.
2. `skills/flutter-sdk-changelog`: Widget deprecations, API replacements, Material 3 migrations, and legacy Flutter app rescue.

---

## 🔄 Runbook 1: Updating for New Dart SDK Releases

Whenever a new Dart SDK version (for example `3.15.0`, `3.16.0`, `4.0.0`) is released:
1. **Source Upstream**: Fetch `https://raw.githubusercontent.com/dart-lang/sdk/main/CHANGELOG.md`.
2. **Audit Experimental Flags**:
   - Run `dart compile exe --help -v` to inspect all active `--enable-experiment` flags.
   - If any experimental flag graduated to stable in this release (for example `variance` or `macros`), move it from active experiments to the **Graduated Stable Matrix** in `skills/dart-sdk-changelog/references/experimental-features-guide.md`.
   - Add any newly introduced experimental flags to the active matrix with syntax examples.
3. **Author Version Guide**: Create `skills/dart-sdk-changelog/references/whats-new-in-dart-X-Y.md` with side-by-side Before/After code snippets.
4. **Update Matrices**: Update `skills/dart-sdk-changelog/SKILL.md`, `version-matrix.md`, and `README.md`.

---

## 👀 Upcoming: Dart 4 Watchlist (Links Only — Not Yet in `SKILL.md`)

Dart 4 is tentatively scheduled for **Q2 2027**. Do **not** update `skills/dart-sdk-changelog/SKILL.md` triggers, `version-matrix.md`, or `skills-lock.json` for Dart 4 as a shipped SDK until Dart 4 beta/stable releases land. Use these links as reference when auditing Dart 3.14+ prep notes and preparing the eventual Dart 4 guide:

- **Living migration guide**: [Prepare for Dart 4](https://dart.dev/resources/dart-4-migration) (shortlink: [dart.dev/dart-4](https://dart.dev/dart-4), Markdown: [dart-4-migration.md](https://dart.dev/resources/dart-4-migration.md))
- **Pre-3.0 language version cutoff & `dart migrate` Pub workspaces gap**: [dart-lang/sdk#65176](https://github.com/dart-lang/sdk/issues/65176)
- **Legacy web & JS interop removal**: [dart-lang/sdk#63919](https://github.com/dart-lang/sdk/issues/63919), [dart-lang/sdk#64523](https://github.com/dart-lang/sdk/issues/64523) (`--no-deprecated-js-interop` in Dart 3.14, rejected by default in Dart 3.15)
- **`dart:mirrors` removal**: [dart-lang/sdk#44489](https://github.com/dart-lang/sdk/issues/44489) (`@deprecated` in Dart 3.14)
- **`dart pub global` replacement**: [dart-lang/sdk#64955](https://github.com/dart-lang/sdk/issues/64955)
- **`package:dart_internal` removal**: [dart-lang/language#4744](https://github.com/dart-lang/language/issues/4744)
- **Multiple `show`/`hide` combinators (language version 3.15)**: [dart-lang/language#2824](https://github.com/dart-lang/language/issues/2824)
- **Legacy function type & `typedef` syntax (language version 4.0)**: [dart-lang/language#2901](https://github.com/dart-lang/language/issues/2901), [dart-lang/language#2517](https://github.com/dart-lang/language/issues/2517)
- **32-bit IA32 VM removal**: [dart-lang/sdk#59698](https://github.com/dart-lang/sdk/issues/59698)
- **SDK upper-bound guidance**: Keep package constraints at `<4.0.0` ahead of Dart 4 beta.

---

## 🔄 Runbook 2: Updating for New Flutter Framework Releases

Whenever a new Flutter version (for example `3.47.0`, `3.50.0`, `4.0.0`) is released:
1. **Source Upstream**:
   - Query the official Google Cloud Storage archive manifest at `https://storage.googleapis.com/flutter_infra_release/releases/releases_linux.json` (or `https://flutterreleases.com/releases.json`) to confirm the exact canonical Flutter version, release date, and bundled Dart SDK version.
   - For major `.0` feature releases, inspect release notes and framework deprecations at `https://docs.flutter.dev/release/release-notes`.
   - For hotfix or patch releases (for example `3.47.6`), inspect the changelog anchor at `https://github.com/flutter/flutter/blob/stable/CHANGELOG.md`.
2. **Update Version Matrix**: Add the release row to `skills/flutter-sdk-changelog/references/flutter-to-dart-version-matrix.md` with bundled Dart SDK and engine milestones.
3. **Document Widget Deprecations**: Add newly deprecated widgets/methods to `skills/flutter-sdk-changelog/references/widget-deprecations-and-replacements.md`.
4. **Update Fast Replacement Tables**: Update `skills/flutter-sdk-changelog/SKILL.md` and `README.md`.

---

## 📏 Quality & Style Guidelines

1. **Precision**: All `minSdk` and Flutter version numbers must reflect official release changelogs accurately.
2. **Phrasing Standard**: Never use abbreviations `e.g.` (use **"for example"**) or `i.e.` (use **"that is"**).
3. **Code Examples**: Provide runnable, modern, and idiomatic Dart & Flutter code snippets demonstrating new syntax and widgets.
4. **Verification & Indexing**:
   - Run `dart run tool/update_skills_index.dart` after modifying any `SKILL.md` to refresh `skills-lock.json` and computed SHA-256 hashes.
   - Run `dart test` and `dart analyze --fatal-infos` to verify that all links, YAML frontmatters, and style constraints pass quality gates.
5. **Action-Oriented Skill Triggers**: When authoring or editing `SKILL.md` frontmatter descriptions, always use action-oriented, imperative coding triggers (for example "authoring or refactoring code", "inspecting pubspec.yaml sdk constraints", "writing control flow", "handling deprecated widgets") rather than passive conversational FAQ triggers (such as "whenever the user asks 'what's new in...'"). This guarantees autonomous agent routers activate the skill during proactive code generation.

