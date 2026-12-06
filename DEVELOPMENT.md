# 开发与验证

## 本地构建

从仓库根目录运行命令。需要 JDK 21、Android SDK 平台 36 和 37、NDK `29.0.14206865`
及 CMake `3.22.1`。如需用 `adb` 安装 APK，还需 Android SDK Platform-Tools。
首次构建会下载依赖并由 CMake 获取固定版本的 Purism Core 源码。

| 用途 | Windows | macOS/Linux |
| --- | --- | --- |
| 构建 Debug APK | `./gradlew.bat :ping:assembleDebug` | `bash gradlew :ping:assembleDebug` |
| 运行 JVM 单元测试和 Lint | `./gradlew.bat :ping:testDebugUnitTest :ping:lintDebug` | `bash gradlew :ping:testDebugUnitTest :ping:lintDebug` |

构建完成后，APK 位于 `ping/build/outputs/apk/debug/ping-debug.apk`。
可以将它传到设备上安装，也可以连接已启用 USB 调试的设备，运行
`adb install -r ping/build/outputs/apk/debug/ping-debug.apk`。

## Android 构建变体

| 变体 | 包名 | 图标标识 |
| --- | --- | --- |
| debug | `com.storyteller_f.ping.debug` | 蓝色 DEBUG ribbon |
| alpha | `com.storyteller_f.ping.alpha` | 橙色 ALPHA ribbon |
| release | `com.storyteller_f.ping` | 原始图标 |

使用 `./gradlew.bat :ping:assembleDebug`、`:ping:assembleAlpha` 或
`:ping:assembleRelease` 构建。macOS/Linux 使用 `bash gradlew` 执行相同任务。
三个包名可并存，数据和已设置的壁纸组件分别独立。
三种构建均只打包 Purism JNI 支持的 arm64-v8a、x86_64、x86，避免其他依赖
夹带未提供 Core 的 ABI，导致安装后无法加载原生库。
EasyLauncher 6.4.1 为 debug、alpha 的普通及圆形启动图标生成 ribbon。
启动图标使用浮萍/壁纸叶片设计，源文件和再生成说明见 [artwork](artwork/README.md)。
自适应图标分离纯色背景与带波纹镂空的矢量前景，普通、圆形 PNG 覆盖五种密度。

alpha 继承 release 的混淆、资源压缩和签名配置，版本名追加 `-alpha`，依赖模块
使用 release 变体；不启用 debug 的 LeakCanary。发布签名需要
`storyteller_f_sign_path`、`storyteller_f_sign_alias`、
`storyteller_f_sign_store_password`、`storyteller_f_sign_key_password` 环境变量。
本地未提供签名时，alpha/release 产物为 unsigned APK，须签名后才能安装。
构建产物保存在 `ping/build/outputs/apk/` 下对应变体的目录。CI 触发条件、签名配置和
GitHub Release 上传流程见[发布指南](.github/RELEASING.md)。

## 专题

- [Live2D 开发与验证](docs/live2d-verification.md)涵盖 Purism Core、Framework、模型和 GPU 验证。
- [视频壁纸端到端验证](docs/video-wallpaper-verification.md)涵盖设备要求、运行命令、壁纸恢复与测试素材。
