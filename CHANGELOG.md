# Changelog

This changelog tracks notable changes. Planned work remains in the
[roadmap](docs/ROADMAP.md).

## Unreleased

### Added

- Optimized repository artwork and reusable app, browser-extension and favicon
  assets, with ImageMagick regeneration instructions.
- The project logo at the top of the README.
- A warning on standard error for passphrases shorter than 15 characters.

### Changed

- `seso generate` prompts for an omitted `--service` or `--username` instead of
  requiring both, keeping them out of process listings and shell history.
- Clipboard cleanup leaves empty or non-text clipboard content untouched instead
  of clearing it.
- CI actions are pinned to commit SHAs and kept current by Dependabot.
- The native `aarch64-apple-darwin` CI job runs on `macos-26` instead of
  `macos-15`, whose runners repeatedly failed to pick the job up.

### Security

- Updated `ctutils` (RUSTSEC-2026-0385), `rustix` (RUSTSEC-2026-0486) and the
  yanked `clipboard-win` in the lockfiles.
- Updated the test-only `serde_json` (RUSTSEC-2026-0649, -0650, -0659) and the
  yanked `pin-project-lite` in the lockfile.
- The HMAC keystream buffer is zeroized on drop, and the standard-input
  passphrase buffer is preallocated so it is never reallocated.

## [0.1.0] - 2026-10-17

Initial development source release for the shared Rust libraries and CLI. No
prebuilt binaries or crates.io packages are included. This is not a stable
release or an independent security audit. NFC normalization and iOS/Android
verification remain deferred.

### Added

- A Rust core for deterministic password derivation using the versioned
  `secret-sorbet-core-v1` profile, Argon2id, and an HMAC-SHA-512 byte stream.
- Customizable output policies with ASCII character classes, allowed character
  sets, and minimum counts.
- Login password helpers with default login variables, input validation, and a
  revision counter for password rotation.
- The `seso` CLI, with hidden passphrase prompts, interactive input, and
  passphrase input from standard input for automation.
- Opt-in password printing and clipboard delivery with timed cleanup behavior;
  platform clipboard history protections depend on OS support and third-party
  clipboard managers.
- Safe CLI diagnostics on standard error, separated from requested password
  output.
- A checked-in compatibility vector, property tests, a policy fuzz target, and
  CI configuration for formatting, linting, tests, dependency audits, fuzz
  smoke checks, and six native desktop targets. Configured targets do not by
  themselves establish that cross-platform execution has been verified.
- Fifteen additional synthetic raw-login vectors and independent Python/libargon2
  reproduction, plus pinned context, salt, key, HMAC, Unicode, and policy-boundary
  contracts. The original v1 vector remains unchanged.
- A native CI harness for serialized debug/release workspace tests on six desktop
  targets, with clean-checkout checks and retained compiler/runtime, commit,
  lockfile, fixture, and command-status metadata.
- Emulated debug/release core and password fixture jobs for GNU Linux i686,
  ARMv7, and big-endian s390x, with QEMU runtime identity and setup provenance.
- An explicit v1 support/input/recovery contract and public API documentation
  covering exact Unicode bytes, whitespace/case rules, memory/thread requirements,
  and the distinction between shared-library evidence and planned applications.
- A README compatibility matrix with per-target verified CI job links and a
  separate live workflow badge for `main`.
- Repository documentation conventions, an implementation plan, and a
  canonical TODO list linked to the roadmap.

### Changed

- The tested Rust baseline is pinned to 1.98.0; fuzzing explicitly selects nightly.
- Repository documentation lives under `docs/`, with implementation plans under
  `docs/plans/` and phase/slice progress in `docs/ROADMAP.md`.

### Security

- CLI diagnostics omit passphrases, generated passwords, service names,
  usernames, and counters.
- Passphrases held by login inputs use zeroizing memory and are redacted from
  their debug representation.
- Clipboard cleanup preserves newer contents when verification succeeds and
  clears the clipboard for safety when verification fails. Cleanup and history
  protection limits are described in the [CLI guide](app/cli/README.md).

### Fixed

- Custom policies longer than 256 characters can now place required character
  classes instead of looping indefinitely. Existing successful v1 outputs retain
  their byte mapping, including long policies with no required positions.

[0.1.0]: https://github.com/tedla-brandsema/secret-sorbet/releases/tag/v0.1.0
