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

## [1.1.1] - 2026-12-31

### Added

- Expanded the in-app user manual with clickable links, updated troubleshooting steps, and matching English and Burmese content.

### Fixed

- Fixed responsive layout issues across chips, status labels, forms, bottom navigation, and the Logs header so long translations and narrow screens no longer squeeze, overlap, or truncate controls.

## [1.1.0] - 2026-12-30

### Added

- English and Burmese language support across the app, with an in-app language switcher in Settings.
- Localized screens, setup and OEM guidance, user manual, notifications, and date/time formatting.

## [1.0.1] - 2026-12-30

### Fixed

- Fixed forwarded SMS staying stuck in Pending on Android 11 and older:
  expedited delivery workers now provide the required foreground notification,
  and queued outbox rows are rescheduled automatically on app start or update.
- Fixed Telegram setup and delivery edge cases: trailing whitespace in bot
  tokens and chat IDs is trimmed, chat auto-detect recognizes membership and
  channel updates, invalid tokens are rejected without leaking into errors, and
  "chat not found" errors include actionable guidance.
- Debug builds now fall back to a supported local JDK when the default Java is
  newer than Gradle 8.13 supports.

### Notes

- APK SHA-256: `d2cc3b5f977397f2c6e6ff0aed2dfed36f39317d3ad4b4f832a97e689c0d26e2`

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
