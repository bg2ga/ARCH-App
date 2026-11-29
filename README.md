# ARCH 公开版 Android 对讲应用

本仓库只发布 ARCH 公开版源码。协会版、海能达版、海外版和公网版位于私有仓库，不属于本公开仓库。

## 当前版本

- 版本：`3.2.160-PUBLIC`
- versionCode：`678`
- Application ID：`cn.arch.dmr.public`
- 构建任务：`assemblePublicEditionRelease`

## 本次更新

- 麦克风发射基准内置为 -15 dB；界面仍显示 0 dB，实际输出采用新的安全基准。
- 海能达设备原先需要 -30 dB 的场景，现在设置 -15 dB 即可达到同等输出。
- 新 YSF 通话开始时重置解码器预测状态并清空旧接收队列。
- YSF 第一帧增加 20 ms 淡入，减少首字起播爆音。
- 接收音量、扬声器增益、AGC、降噪和音频路由未改变。
- 保留此前的 D-Star 预缓冲、在线升级校验、PTT 权限收紧和录音资源释放修复。

## 构建

环境要求：JDK 17、Android SDK 34、Android Build Tools 34.0.0、仓库自带 Gradle Wrapper 8.9。

```bash
./gradlew clean assemblePublicEditionRelease
```

正式签名材料不包含在仓库中。详细步骤见 `BUILD-INSTRUCTIONS.md`。

## 仓库范围

本仓库不包含协会版、海能达版、海外版、公网版、APK、AAB、签名密钥或本地配置。

## 许可

GNU General Public License v3.0 only，详见 `LICENSE`。