# ARCH 公开版 Android 对讲应用

本仓库只发布 ARCH 公开版源码。协会版、海能达版、海外版和公网版位于私有仓库。

## 当前版本

- 版本：`3.2.162-PUBLIC`
- versionCode：`680`
- Application ID：`cn.arch.dmr.public`
- 构建任务：`assemblePublicEditionRelease`

## 本次更新

- 各种语音模式的通话组、服务器、模块和网络房间选择立即保存并恢复。
- 重新打开软件时恢复上次语音模式。
- 启动阶段和服务端房间表返回前，不再使用临时列表覆盖已保存的选择。
- 通讯录在首次安装、缓存缺失、过期或数据不足时自动下载。
- 本地缓存先显示，联网更新后自动刷新当前呼号和上次呼叫。

## 构建

环境要求：JDK 17、Android SDK 34、Android Build Tools 34.0.0、Gradle Wrapper 8.9。

```bash
./gradlew clean assemblePublicEditionRelease
```

正式签名材料不包含在仓库中。详细步骤见 `BUILD-INSTRUCTIONS.md`。

## 许可

GNU General Public License v3.0 only，详见 `LICENSE`。