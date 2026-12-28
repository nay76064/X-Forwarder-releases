# Privacy Policy — X Forwarder

_Last updated: 2026-12-28_

## Summary

X Forwarder is an on-device SMS forwarder. It has no backend, no account, no
analytics, and no telemetry. SMS messages are forwarded only to the
destinations you configure on your device.

## Data the app handles

- **Stored on your device:** settings, destination configuration, optional
  delivery logs, and outbox entries. Destination secrets (Telegram bot tokens
  and SMTP passwords) are encrypted with an Android Keystore AES-256-GCM key.
- **Sent to a server:** only the messages you configure it to forward, and only
  to the destinations you configure:
  - Telegram Bot API (`api.telegram.org`) for Telegram destinations,
  - your configured SMTP server for email destinations,
  - your mobile carrier for SMS destinations.
  No data is sent to the app developer or any other server.
- **Analytics / crash reports:** none.

## Permissions

- `RECEIVE_SMS` — receive incoming SMS to forward (core function).
- `SEND_SMS` — requested only when you save an SMS destination.
- `INTERNET` and `ACCESS_NETWORK_STATE` — deliver Telegram/email messages and
  wait for connectivity.
- `POST_NOTIFICATIONS` — show delivery and optional keep-alive notifications.
- `RECEIVE_BOOT_COMPLETED` — resume pending work after reboot.
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE` — optional keep-alive
  mode with a persistent notification.
- `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` — setup step to keep forwarding active
  on aggressive OEM battery managers.

The app does not request `READ_SMS` or `READ_PHONE_STATE`.

## Third-party services

- **Telegram** — if you configure a Telegram destination, message content is
  sent to the Telegram Bot API; Telegram's privacy policy applies.
- **Your email provider** — if you configure an email destination, message
  content is sent through your configured SMTP server; that provider's privacy
  policy applies.
- **Your mobile carrier** — if you configure an SMS destination, forwarded SMS
  are sent through your carrier and carrier charges apply.

## Data retention and deletion

Logs are pruned on a schedule by age (default 30 days) and row count (default
1000), whichever is reached first. Outbox entries are removed after delivery or
after the configured failure retention period. Privacy mode prevents message
bodies from being stored in logs. Uninstalling the app removes its local data.

## Children

The app is not directed at children under 13.

## Changes

Material changes to this policy will be announced in the release notes.

## Contact

**nay76064@gmail.com** — or open the **Security** tab of this repository and
choose *Report a vulnerability* for security-sensitive reports.
