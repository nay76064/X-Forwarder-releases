# X Forwarder

On-device SMS forwarder for Android. Incoming SMS are filtered, optionally shaped (template / OTP mode), and forwarded to Telegram, email (SMTP), and/or other phone numbers. Everything runs on the phone: no backend, no account, no analytics, no telemetry.

**⬇ Download the signed APK from the [latest release](https://github.com/nay76064/X-Forwarder-releases/releases/latest)**

## Features

- **Filters** — global sender allowlist / blocklist and keyword include/exclude lists; blocked messages are logged as skipped.
- **Template and OTP modes** — customizable message template with `{sender}`, `{body}`, `{time}`, `{sim}`, `{device}` placeholders; OTP mode extracts and highlights a 4–8 digit code.
- **Destinations** — Telegram (one or more chat IDs), email (TLS-only SMTP with Gmail/Outlook/Yahoo/custom presets), and SMS to phone numbers, each with a test button and enable toggle.
- **Reliable delivery** — persistent outbox with network-aware WorkManager retries, exponential backoff, SMS rate limits, duplicate suppression, and loop prevention.
- **Setup wizard** — permissions, Android 13+ restricted-settings help, OEM battery/autostart guidance, first destination, and test.
- **Privacy first** — logs pruned by age/count, optional privacy mode that does not store message bodies, secrets encrypted with Android Keystore, and config export/import with optional passphrase encryption.
- **Works after reboot** — boot receiver reschedules pending deliveries; optional keep-alive foreground service for aggressive OEM battery managers.

## Install

1. Download `x-forwarder-<version>.apk` from the
   [Releases page](https://github.com/nay76064/X-Forwarder-releases/releases).
2. Open the file on your Android device and allow installation from that source
   when prompted (sideload).
3. Requires **Android 8.0 (API 26)** or newer.

Every build is signed with the same certificate, so updates install in place —
no uninstall, no data loss.

### Verify your download

- **Signing certificate** — every release APK must present this SHA-256 digest:

  `72921989ade30275a24b012a050b98be488a7219e180562a3fd549ceb3e661c2`

  ```bash
  apksigner verify --print-certs x-forwarder-<version>.apk   # compare the SHA-256 digest
  ```

- **File checksum** — each release ships a `.sha256` asset next to the APK, and
  the release notes repeat the digest:

  ```bash
  sha256sum -c x-forwarder-<version>.apk.sha256
  ```

## Setup notes

Complete the in-app setup wizard on first launch. It walks through disclosure,
permissions, battery/OEM reliability, adding a first destination, and sending a
test message.

- **Android 13+ restricted settings:** if SMS permission is refused without a
  dialog, open App info → ⋮ → **Allow restricted settings**, then grant SMS
  permission again.
- **Telegram:** create a bot with **@BotFather**, send it a message, paste the
  bot token in the app, then use **Auto-detect chat IDs** or enter chat IDs
  manually and send a test.
- **Email:** Gmail requires 2-Step Verification and an **App Password**; the
  app includes Gmail, Outlook, Yahoo, and custom SMTP presets. Only TLS
  (implicit or STARTTLS) is supported.
- **SMS:** SMS destinations request `SEND_SMS` when first saved and carrier
  charges apply; rate limits guard against runaway costs.
- **Background reliability:** disable battery optimization for X Forwarder and
  follow the brand-specific OEM guide in the app (autostart, lock in Recents,
  optional keep-alive).

## App info

| | |
|---|---|
| Android package | `com.xforwarder` |
| Current version | see the [Releases page](https://github.com/nay76064/X-Forwarder-releases/releases/latest) |
| Platform | Android 8.0 (API 26) or newer; `versionCode` increments on every release |
| Source code | Not published — this repository distributes binaries only |
| License | Proprietary — see [LICENSE](LICENSE) |
| Privacy | [PRIVACY.md](PRIVACY.md) |
| Changelog | [CHANGELOG.md](CHANGELOG.md) |

## Cutting a release (maintainers)

Releases are built from the private source repository
(`nay76064/X-Forwarder`); this repository publishes them.

The short version, from the source-repo clone:

```bash
RELEASES_DIR=../X-Forwarder-releases scripts/release.sh --tag vX.Y.Z
```

It validates the version fields (`versionName`/`versionCode` in
`app/build.gradle.kts`) and the CHANGELOG section, builds, checks the signer
fingerprint, pushes the source tag and waits for preflight, pushes the releases
tag, uploads the APK and its `.sha256` to the **draft** release, and publishes
only after both assets are attached. `--resume` continues an interrupted run.

Manual order (identical, and every doc uses it):

1. **Source repo** — bump `versionCode`/`versionName`, build, verify the signer
   fingerprint, commit on `main`.
2. **This repo** — add a `## [X.Y.Z] - YYYY-MM-DD` section to
   [CHANGELOG.md](CHANGELOG.md) (heading at column 1, non-empty body, APK
   SHA-256 under `### Notes`), commit and push.
3. **Source repo** — tag and push, then wait for the preflight to pass:

   ```bash
   git tag -a vX.Y.Z -m "X Forwarder vX.Y.Z" && git push origin vX.Y.Z
   ```

4. **This repo** — tag and push. The [release workflow](.github/workflows/release.yml)
   creates or updates a **draft** Release from that CHANGELOG section. Re-running
   it never creates a second draft.
5. **Attach and publish** — upload the APK and `.sha256` to the draft (by
   release id; drafts are not reachable by tag), verify both assets, then
   publish. `scripts/release.sh` does this automatically.

If the workflow fails, nothing is published and `/releases/latest` does not
move. Fix the cause on `main`, delete any leftover draft, temporarily disable
the *Release tags are immutable* ruleset (Settings → Rules), delete and
re-create the tag, then re-enable the ruleset.

Keystores, signing passwords and other credentials never leave the
maintainer's machine and are never committed here (see [.gitignore](.gitignore));
APKs are attached to GitHub Releases, never committed to git.

## Security

Report a vulnerability privately — see [SECURITY.md](SECURITY.md).

## License

Proprietary software. Free to download and use personally; the source code is
not published, and redistribution or modification is not permitted. See
[LICENSE](LICENSE) for the full terms.
