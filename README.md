# 萍（Ping）

萍是一款 Android 动态壁纸应用，可将本地视频、glTF 3D 模型或 Live2D 模型设为壁纸。

## 安装

设备需运行 Android 8.0（API 26）或更高版本、支持动态壁纸，并支持 `arm64-v8a`、`x86_64` 或 `x86`。
可以在 [GitHub Releases](https://github.com/storytellerF/Ping/releases) 查看已发布的 APK。
如果没有可下载的 APK，按[开发指南](DEVELOPMENT.md#本地构建)从源码构建并安装 Debug APK。

## 设置壁纸

1. 打开萍，点击右下角的“添加视频”按钮，在系统文件选择器中选择视频或模型包。
2. 长按导入后的壁纸卡片打开系统预览，再在系统界面确认设置壁纸。

视频可以先用设备能够播放的 MP4。3D 与 Live2D 模型使用 ZIP 格式打包，分别将扩展名设为 `.world` 和 `.book`。
将 `.gltf` 或 `.model3.json` 放在对应压缩包的根目录，保留模型引用的纹理等资源及其相对路径。
Live2D 壁纸支持自动动作与物理效果，点击和拖拽壁纸时模型不会响应。
