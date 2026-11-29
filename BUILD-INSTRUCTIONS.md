# ARCH 公开版构建说明

## 环境

- JDK 17
- Android SDK Platform 34
- Android Build Tools 34.0.0
- Gradle Wrapper 8.9
- Android Gradle Plugin 8.5.2

## 构建

```bash
./gradlew clean assemblePublicEditionRelease
```

输出目录：`app/build/outputs/apk/publicEdition/release/`。

## 签名

仓库不包含正式签名密钥。正式构建时仅在本机通过未提交的环境变量或 Gradle 配置提供签名材料。

不得提交 APK、AAB、`*.jks`、`*.keystore`、`keystore.properties`、`local.properties`、Token 或密码。