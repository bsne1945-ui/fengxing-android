# Contributing

Thanks for your interest in FengXing Accelerator.

## Before you start

- Search existing issues before opening a new one.
- Never include server credentials, subscription URLs, keystores,
  signing passwords, or personal data in issues, pull requests, or logs.
  Redact IP addresses and UUIDs from configuration snippets.
- This project is a derivative of sing-box for Android. Core protocol
  bugs that also reproduce in upstream sing-box should be reported
  upstream; UI, packaging, and FengXing-specific issues belong here.

## Development

Requirements: JDK 17, Go 1.26+, Android SDK (API 36),
NDK 28.0.13004108. Build `libbox.aar` as described in the README,
then run:

```bash
./gradlew :app:assemblePlayRelease
```

## Pull requests

- Keep changes focused; one topic per pull request.
- Describe what changed, why, and how you tested it (device model,
  Android version, and steps are helpful).
- Do not commit `local.properties`, keystores, `app/libs/`, or a
  `default_config.json` containing real server credentials.
- By contributing, you agree that your contribution is licensed under
  the GNU General Public License v3.0.
