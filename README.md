# FengXing Accelerator

[简体中文](README.zh-CN.md)

FengXing Accelerator is an Android network client built on the
[sing-box](https://github.com/SagerNet/sing-box) core. It provides a
Material Design 3 interface for importing and managing proxy profiles,
per-app proxy rules, and one-tap connection from the dashboard.

> FengXing is an independent derivative of
> [sing-box for Android](https://github.com/SagerNet/sing-box-for-android).
> It is not affiliated with or endorsed by the sing-box project or its
> authors. See [LICENSE](LICENSE) for the license terms.

## Features

- sing-box core with support for the protocols sing-box provides,
  including Hysteria2 and VLESS with Reality
- Local and remote profile import, including QR code import
- Per-app proxy selection
- Material Design 3 interface with dashboard, groups, connections,
  and log views
- No ads; profiles are stored locally on the device
- Open-source builds do not bundle any server credentials — bring
  your own profile or subscription

## Screenshots

| | | |
|---|---|---|
| ![Screenshot 1](app/src/other/play/listings/en-US/graphics/phone-screenshots/1.png) | ![Screenshot 2](app/src/other/play/listings/en-US/graphics/phone-screenshots/2.png) | ![Screenshot 3](app/src/other/play/listings/en-US/graphics/phone-screenshots/3.png) |

## Building

Requirements:

- JDK 17
- Go 1.26+
- Android SDK (API 36) and NDK 28.0.13004108

Build the libbox core first:

```bash
git clone --depth 1 https://github.com/SagerNet/sing-box.git sing-box-src
cd sing-box-src
go run ./cmd/internal/build_libbox -target android
mkdir -p ../app/libs
cp libbox.aar ../app/libs/
cd ..
```

Then build the app:

```bash
./gradlew :app:assemblePlayRelease
```

Release signing is optional for local builds. To sign a release build,
create `local.properties` (never commit it) with:

```properties
KEYSTORE_PASS=your-keystore-password
ALIAS_NAME=fengxing
ALIAS_PASS=your-key-password
```

and place your keystore at `app/release.keystore`. GitHub Actions builds
use repository secrets for the same values; see
`.github/workflows/build.yml`.

### Default profile

The app can create a default profile on first launch from
`app/src/main/assets/default_config.json`. The open-source tree ships
only a placeholder example. If you build a private variant with your
own built-in node, replace that file locally and **never commit real
server addresses or credentials to a public repository**.

## Contributing

Issues and pull requests are welcome. Please read
[CONTRIBUTING.md](CONTRIBUTING.md) first, and never include server
credentials, subscription links, or personal data in issues or logs.
For security reports, see [SECURITY.md](SECURITY.md).

## License

GNU General Public License v3.0, with the additional term from the
upstream project that derivative works may not use the original name
or imply association with the original application. See
[LICENSE](LICENSE).
