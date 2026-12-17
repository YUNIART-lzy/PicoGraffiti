# 空间涂鸦 · Spatial Graffiti

PICO 混合现实绘画应用，版本 1.7.1（9），包名 `com.yuniart.spatialgraffiti`。支持贴面喷绘、凌空绘画、注视选中与捏合调色，以及本地作品保存和双手缩景查看。

## 1.7.1 更新

首页新增退出确认。马克笔、排刷和毛笔根据虎口和捏合位置确定笔轴，左右手均可使用。手持和射线模式共用握笔方向。喷漆罐沿用原来的握法。

从仓库上一版 1.5.0 升级还包括中英文切换、扇形画具、可固定的调色盘、凌空绘画后补扫、草稿恢复、三维封面和保存后直接查看缩景。编辑含房间模型的作品时默认保留原模型。

## 工程结构

这是 Unity 6000.3.25f1 导出的 Android Gradle 工程。使用 Android Studio 打开仓库根目录，选择 `launcher` 模块。目标架构为 ARM64，最低 Android API 29。实际运行需要支持相应 PICO XR 能力的头显。

- `launcher` 包含启动配置和 Android 资源。
- `unityLibrary` 包含 Unity 运行时、PICO 插件、游戏资源和本次导出配套的预编译 IL2CPP 原生库。构建 APK 无需安装 Unity 编辑器。
- 本仓库不含 Unity 场景源文件和 C# 源码。修改游戏逻辑后需从原 Unity 工程重新导出，配套更新原生库与游戏数据。

## 构建调试包

准备 JDK 17、Android SDK Platform 36、Build Tools 36.0.0 和 NDK 27.2.12479018。项目使用 Gradle 9.3.1 与 Android Gradle Plugin 9.0.0。通过 Android Studio 设置 SDK 路径，或在终端设置 `ANDROID_HOME` 和 `JAVA_HOME`。首次构建需联网获取 Gradle 和依赖。

在 Windows PowerShell 中运行

```powershell
.\gradlew.bat :launcher:assembleDebug
```

在 macOS 或 Linux 上运行

```sh
./gradlew :launcher:assembleDebug
```

输出文件为 `launcher/build/outputs/apk/debug/launcher-debug.apk`。调试签名由本机生成。正式发布需另行配置签名。若头显中已有不同签名的安装包，请先备份本地作品，卸载会删除应用数据。

## 头显操作

开启手部追踪。注视按钮并捏合确认，眼动不可用时使用头部朝向。默认抬左手打开面板，右手绘画。调色时先选中控件，捏住后移动绘画手微调。首次扫描需允许空间数据访问。作品保存在设备本地，附带的房间模型按识别类别配色。

字体许可见 [Source Han Sans](SourceHanSans-License.txt)。Unity 与 PICO 运行库适用各自的许可条款。
