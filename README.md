# MonoIcon

MonoIcon 为 HyperOS 应用换上随壁纸配色或自定义配色的单色图标。可预览和调整图标形状、大小与白边，并为单个应用设置图标来源优先级。

- [下载最新版](https://github.com/Xposed-Modules-Repo/com.jerrey.monoicon/releases/latest)
- [使用说明和源码](https://github.com/Jerrey-liang/MonoIcon#readme)
- [反馈问题](https://github.com/Jerrey-liang/MonoIcon/issues)

**2.9.0** 支持分别调整浅色和深色图标的前景与背景。游戏、中国大陆应用和其他应用可以各用一套图标来源顺序。新增图案镂空，内置 Lawnicons 图案增至 652 张。

- HyperOS 4 升级后请重启一次手机，让固定在系统桌面的小米云服务和云盘快捷方式也能跟随图标配色。
- HyperOS 3 可在「模块设置」的「实验功能」中开启「优化应用抽屉滚动」和「搜索推荐图标」。两项默认关闭，更改后请重启系统桌面。

## 安装

需要 Android 15 或更新版本、arm64 设备、Root 权限和支持 API 102 的 LSPosed。

1. 安装 APK，在 LSPosed 启用 MonoIcon。
2. HyperOS 4 勾选「系统界面」和「系统框架」。HyperOS 3 勾选「系统桌面」和「系统界面」。
3. 打开 MonoIcon 并授予 Root 权限。HyperOS 4 首次启用「系统框架」后重启手机。

在 HyperOS 4 上卸载前，先在 MonoIcon 关闭「启用模块」，等待原主题图标恢复。 [排查与恢复](https://github.com/Jerrey-liang/MonoIcon#已知限制与排查)

## English

MonoIcon gives HyperOS apps monochrome icons that match your wallpaper or a colour you choose. Preview and adjust icon shapes, sizes and borders, and choose the icon source priority for individual apps.

- [Download](https://github.com/Xposed-Modules-Repo/com.jerrey.monoicon/releases/latest)
- [User guide and source](https://github.com/Jerrey-liang/MonoIcon#english)
- [Report an issue](https://github.com/Jerrey-liang/MonoIcon/issues)

**Version 2.9.0** lets you adjust foreground and background colours separately for light and dark mode. Games, mainland Chinese apps and other apps can each use a different icon source order. You can now cut out artwork, and the bundled Lawnicons collection has grown to 652 designs.

- On HyperOS 4, reboot once after updating so that pinned Xiaomi Cloud and Mi Drive shortcuts on the system launcher can use your icon colours.
- On HyperOS 3, open **Experimental features** in **Module settings** to enable **Smoother app drawer scrolling** or **Search suggestion icons**. Both are off by default. Restart the system launcher after making changes.

### Installation

Requires Android 15 or newer, an arm64 device, root access and LSPosed with API 102 support.

1. Install the APK and enable MonoIcon in LSPosed.
2. On HyperOS 4, select **System UI** and **System Framework**. On HyperOS 3, select **System launcher** and **System UI**.
3. Open MonoIcon and grant root access. On HyperOS 4, reboot after enabling the **System Framework** scope for the first time.

On HyperOS 4, turn off **Enable module** in MonoIcon and wait for the original theme icons to return before uninstalling. [Troubleshooting and recovery](https://github.com/Jerrey-liang/MonoIcon#known-limits-and-troubleshooting)

## Licence

MonoIcon is licensed under **GPL-3.0-or-later**. [Licence and third-party notices](https://github.com/Jerrey-liang/MonoIcon#licence)
