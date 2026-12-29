# AppGuard

AppGuard gives you per-app privacy controls on rooted Android. Choose which apps to manage and what each one can access. Policies and audit logs stay on the device.

**Upgrading to 0.6.0?** Check your framework first. This version requires **libxposed API 102 or newer** with remote preferences support. It drops the legacy entry point used in 0.5.1. Back up your configuration in **Settings → Backup & restore** before updating.

## Requirements

- Rooted Android 10 or newer.
- LSPosed or a compatible framework with libxposed API 102+ and remote preferences. Tested on Android 14 with Vector 2.2.

## Getting started

1. Install the [latest release](https://github.com/Xposed-Modules-Repo/io.github.imkamaran.appguard/releases/latest) and enable AppGuard in your framework manager.
2. Open AppGuard and check the protection status on Home.
3. In **Apps**, choose an app, enable its policy, select privacy controls and tap **Save**.
4. Confirm the scope request or add the app to AppGuard’s scope in the manager.
5. Restart the selected app, then check **Runtime status** in its policy editor.

## Privacy controls

- Location, including Android and Google Play services location requests
- Wi-Fi network details, carrier and SIM information
- Android ID, advertising ID, App Set ID and device profile
- Language, locale and time zone
- Installed apps, contacts, call log and calendar
- Media library, camera and microphone
- Clipboard reads and sensor groups

The available modes depend on the category. Review the description in the policy editor before saving. You can also use templates, apply changes to multiple apps, set defaults for newly installed apps and pause protection from Home or Quick Settings.

## Activity and limits

Home shows a seven-day overview. The audit log groups events by day and supports filters, event details, local retention limits, and JSON or CSV export. AppGuard has no network permission, accounts or telemetry.

AppGuard operates inside selected app processes. Native code, server-side checks and data collected before the policy took effect may fall outside its coverage. If a hook fails, the app can receive its normal result. System and emergency components are excluded.

[Source and screenshots](https://github.com/imkamaran/AppGuard) · [Compatibility](https://github.com/imkamaran/AppGuard/blob/main/docs/COMPATIBILITY.md) · [Limitations](https://github.com/imkamaran/AppGuard/blob/main/docs/LIMITATIONS.md) · [Report an issue](https://github.com/imkamaran/AppGuard/issues)

Licensed under [GPL-3.0-or-later](https://github.com/imkamaran/AppGuard/blob/main/LICENSE).
