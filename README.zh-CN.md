# 风行加速器 (FengXing Accelerator)

[English](README.md)

风行加速器是一款基于 [sing-box](https://github.com/SagerNet/sing-box)
内核的 Android 网络客户端，提供 Material Design 3 界面，支持导入和管理
代理配置、分应用代理，以及在仪表盘一键连接。

> 风行加速器是 [sing-box for Android](https://github.com/SagerNet/sing-box-for-android)
> 的独立衍生作品，与 sing-box 项目及其作者无关联，也未获其背书。
> 许可条款见 [LICENSE](LICENSE)。

## 特点

- sing-box 内核，支持其提供的协议，包括 Hysteria2、VLESS+Reality 等
- 支持本地与远程配置导入，包括扫码导入
- 分应用代理
- Material Design 3 界面：仪表盘、分组、连接、日志
- 无广告，配置保存在本机
- 开源版本不内置任何服务器凭据，请导入自己的配置或订阅

## 构建

前置要求：JDK 17、Go 1.26+、Android SDK (API 36) + NDK 28.0.13004108。

先编译 libbox 内核：

```bash
git clone --depth 1 https://github.com/SagerNet/sing-box.git sing-box-src
cd sing-box-src
go run ./cmd/internal/build_libbox -target android
mkdir -p ../app/libs
cp libbox.aar ../app/libs/
cd ..
```

再构建应用：

```bash
./gradlew :app:assemblePlayRelease
```

本地构建不需要发布签名。如需签名发布版，在 `local.properties`
（切勿提交到仓库）中填写 `KEYSTORE_PASS`、`ALIAS_NAME`、`ALIAS_PASS`，
并将签名文件放到 `app/release.keystore`。GitHub Actions 使用仓库
Secrets 注入同样的值，见 `.github/workflows/build.yml`。

### 默认配置

应用首次启动可从 `app/src/main/assets/default_config.json` 创建默认
配置。开源代码中只包含占位示例；如果你要构建带自有节点的私有版本，
请在本地替换该文件，**切勿把真实服务器地址或凭据提交到公开仓库**。

## 参与贡献

欢迎提交 Issue 和 PR，请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，
且不要在 Issue 或日志中贴出服务器凭据、订阅链接或个人信息。
安全问题见 [SECURITY.md](SECURITY.md)。

## 许可

GNU General Public License v3.0，并遵循上游附加条款：衍生作品不得
使用原名称或暗示与原应用有关联。见 [LICENSE](LICENSE)。
