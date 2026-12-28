# Changelog

All notable changes to **X Forwarder** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Every release corresponds to a `vX.Y.Z` tag in this repository, and the release
workflow turns the matching section below into that release's notes.

Rules the release workflow enforces (it fails the tag otherwise):

- the heading must be exactly `## [X.Y.Z]` **starting at column 1** (no indent,
  no bullet, no extra text before the bracket);
- the section body must be non-empty;
- CRLF line endings are tolerated, an empty section is not.

## [Unreleased]

## [1.0.0] - 2026-12-28

### Added

- Initial release: on-device SMS forwarding to Telegram, email (TLS-only SMTP),
  and SMS destinations.
- Global sender and keyword filters, template and OTP modes, and durable
  outbox with WorkManager retries and backoff.
- SMS rate limits, duplicate suppression, and loop prevention.
- Setup wizard with Android 13+ restricted-settings help and OEM battery
  guidance; boot receiver and optional keep-alive foreground service.
- Privacy mode, encrypted secrets at rest, encrypted config export/import, and
  scheduled log/outbox pruning.

### Notes

- APK SHA-256: `aa0feffc7bc171472c9e134c004bd2d1ca9dfed00af9166860f42018a1f15b4f`
