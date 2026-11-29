# Hi, I'm cuibolan 👋

> 一个喜欢把 Android 拆开看看的学生。刷机、Root、编内核、写小工具，把折腾出来的经验整理成别人能直接用的东西。

---

## 目前在做的项目

**[yyb-toolbox](https://github.com/cuibolan/yyb-toolbox)** · Python / MIT

安卓引擎工具箱。面向腾讯应用宝电脑版内置的 Android 引擎（Androws / AOSP on Intel Platform，ADB `127.0.0.1:5555`）的 Windows 桌面调试工具：应用管理、microG 一键安装、Magisk 模块管理、Root Shell、Logcat、文件浏览、截图录屏，还有「没 Root 时怎么替换 `system.vhd` 拿到 Root」的完整步骤和风险提示。纯 Python 标准库实现（tkinter + adb），打包成单文件 exe，双击即用。

> 非官方工具，与腾讯公司及其关联方无关。

**[garnet-unlockbl](https://github.com/cuibolan/garnet-unlockbl)** · Python / MIT

红米 Note 13 Pro 5G「强解 BL」流传说法的静态核查工具。只读本地镜像取证、不向设备发包，把「听说可以」变成「有据可查」。

## 在折腾的方向

- **Root 与内核**：Magisk、Zygisk Next、LSPosed；KernelSU / SukiSU + SUSFS 的 GKI 内核构建；小米平板 5（nabu）内核用 clang 编译
- **Windows 里跑 Android**：WSA、MagiskOnWSA 本地化构建，应用宝电脑版 / Androws 引擎的 adb 调试
- **写工具**：Python 单文件小工具，免安装、不依赖第三方包，能双击就跑

## 我的习惯

- **先说风险**：涉及镜像、模块、挂载的操作，写清备份怎么留、坏了怎么还原
- **标清身份**：非官方就是非官方，不借别人名头，也不冒充授权
- **只读优先**：核查类项目坚持不发包、不改设备，能用取证解决就不上设备

## 现在

在读学生，课业之外的时间基本都在这上面。仓库里的 fork 多是我自用的内核与框架（MagiskOnWSALocal、LSPosed、GKI_KernelSU_SUSFS 等），方便随时拉版本、改配置。

## 支持我

这些工具都是自己掏时间、拿真机试出来的。如果它们帮你省下了几个小时，可以在爱发电请我喝杯咖啡 ☕

👉 **[爱发电 · 支持这个项目](https://afdian.com/a/1593-gd57852)**

## 找我

有问题、想交流或者发现 Bug，直接开 Issue，或者在这个仓库里留言都行。
