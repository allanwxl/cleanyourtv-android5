# 小米盒子3增强版（MDZ-18-AA）刷机方案与实机改造调研报告

> **重要提示**：本文档整理了小米盒子3增强版（`MDZ-18-AA`）的社区刷机/精简方案，并结合本仓库在 **Android 5.1（固件 `8.9.6.1538`）实机上的 ADB 调试与改造结果**进行了补充验证。刷机有变砖风险，操作前请务必核对设备型号与固件匹配性，并确保供电稳定。

---

## 一、设备硬件信息与兼容性边界

| 项目 | 参数 / 实机读取结果 |
| :--- | :--- |
| **产品名称** | 小米盒子3增强版（白色扁平方块机身） |
| **硬件型号** | **`MDZ-18-AA`**（实机 `ro.product.model=MiBOX3_PRO`、`ro.product.device=kungfupanda`） |
| **处理器（SoC）** | 联发科 **MediaTek MT8693**（双核 Cortex-A72 + 四核 Cortex-A53；Android 上报平台为 `mt8173`） |
| **ABI 支持架构** | `arm64-v8a, armeabi-v7a, armeabi` |
| **内存与存储** | 2GB RAM + 8GB eMMC ROM（`/data` 分区实际可用空间约 `5.4G`） |
| **外部接口** | 2× USB 2.0、1× HDMI、电源接口（无有线网口，仅支持双频 Wi-Fi） |
| **系统底层** | MIUI TV（基于 **Android 5.1 / API 22**，实机系统版本 `8.9.6.1538`，国内版无 Google 服务框架） |

### 常见兼容性避坑说明
1. **没有 Android 7 / 8 / 9 官方或第三方 ROM**：
   由于联发科 MT8693 源码闭源且 Bootloader 受限，无论是小米官方还是 XDA / 4PDA / GitHub 社区，**都不存在适用于 `MDZ-18-AA`（`kungfupanda`）的 Android 7 / 8 / 9 升级包或 LineageOS 刷机包**。
   - 网上常见的“小米盒子升级 Android 8.0 / 9.0”教程，通常面向晶晨（Amlogic）芯片的小米盒子3国际版（`MDZ-16-AB`）或小米盒子3S（`MDZ-19-AA`）。
2. **严禁混用晶晨（Amlogic）方案的固件与工具**：
   `MDZ-18-AA` 为联发科芯片，与晶晨芯片盒子底层完全不互通，**不能使用晶晨烧录工具（如 USB Burning Tool）或晶晨固件**。
3. **不支持 CoreELEC / Armbian**：
   CoreELEC 与 Armbian 主要面向晶晨（Amlogic）等拥有主线 Linux / 设备树支持的平台，**不支持 MT8693**。
4. **老旧硬件 eMMC 寿命风险**：
   该机型发布年份较早，部分长期使用或久置的机器可能存在 **eMMC 闪存/字库老化**（表现为频繁死机、设置无法保存、开机黑屏、指示灯不亮或反复卡死）。此类问题属于硬件故障，软件刷机无法修复。

---

## 二、主流刷机与优化方案对比

| 方案 | 适用人群与目标 | 难度与风险 | 是否需要 Root / 拆机 | 核心特点 |
| :--- | :--- | :--- | :--- | :--- |
| **方案一：ADB 免 Root 精简 + 替换桌面** | 日常使用、去广告/腾空间/换桌面（**首选推荐**） | 低难度 / 低风险 | 免 Root、免拆机 | 不动底层系统，风险最低；配合本仓库可直接跑起极简桌面 |
| **方案二：Recovery 降级 + Root 深度精简** | 希望彻底删减 `/system` 内置软件、固化系统桌面 | 中难度 / 中风险 | 需 Root、免拆机 | 需降级至可 Root 底包（如 1.4.23 / 1.5.2），配合 KingRoot/SuperSU |
| **方案三：改造 Android TV 国际版** | 需要旧版 Leanback Android TV 桌面及 Google 框架 | 中高难度 / 中高风险 | 需 Root、免拆机 | 底层依然是 Android 5.1（如 `sfedotoff/mdz18aa_int`），国内需国际网络环境 |
| **方案四：MTK 底层线刷救砖** | 系统损坏、卡开机 Logo、无法进入 Recovery | 高难度 / 高风险 | 无需 Root；死砖可能需短接 | 使用联发科 `SP Flash Tool` 或 `mtkclient` 烧录 `MT8693_Android_scatter.txt` 散包 |

---

## 三、刷机前通用准备与安全原则

1. **核对设备型号**：确认盒子底部/背面标签为 **`MDZ-18-AA`**。
2. **常用硬件工具**：
   - **双公头 USB 数据线**：用于电脑有线 ADB 连接（实测可直接连 Mac/PC，无需无线调试）或 MTK 线刷救砖。
   - **FAT32 格式 U 盘**（1GB–32GB 为宜）与 **USB 鼠标**（Recovery 降级/KingRoot 操作常用）。
3. **桌面替换安全铁律**：
   > ⚠️ **切勿在安装第三方桌面（如本仓库编译的 `cleanyourtv`、FLauncher、ATV Launcher 等）并验证可正常启动之前，隐藏或停用小米原厂桌面 `com.mitv.tvhome`！** 否则按 Home 键会黑屏或找不到启动器。

---

## 四、各方案技术细节整理

### 方案一：ADB 免 Root 精简去广告 + 替换极简桌面（最推荐）

1. **开启开发者模式与 ADB 调试**：
   - 进入小米设置 → **关于**，连续按确认键点击 **产品型号** 或 **安卓版本** 5 次以上开启开发者模式。
   - 返回 **账户与安全**，开启 **安装未知来源的应用** 与 **ADB 调试**。
2. **先安装并实测第三方桌面**：
   - 传统需要 Android 8+ 的现代桌面（如原版 `Gathin23/cleanyourtv`）会因 `INSTALL_FAILED_OLDER_SDK` 无法直接安装；可以使用本仓库回溯的 **`cleanyourtv-android5`（`minSdk 22`）**，或原生支持 Android 5.0+ 的 **FLauncher** / **ATV Launcher**。
   - 先作为普通应用安装并用 `am start -W -n <包名>/<Activity>` 确认能正常进入界面，再处理原厂桌面。
3. **精简与隐藏系统组件（Android 5.1 小米固件实测注意）**：
   - 详见下方[第六节实机验证](#六实机验证与本次改造实战记录8961538--android-51)：在 `8.9.6.1538` 固件上，`pm disable-user` 会被系统权限拒绝，应使用 `pm hide <包名>`、`pm clear <包名>` 以及对非系统冗余包使用 `pm uninstall <包名>`。
4. **（可选）路由器端屏蔽广告域名**：
   若使用支持 AdGuard Home 或 Hosts 过滤的路由器，可配合屏蔽：
   ```text
   ad.mi.com
   ad.xiaomi.com
   cdn.ad.xiaomi.com
   log.ad.xiaomi.com
   api.ad.xiaomi.com
   sdkconfig.ad.xiaomi.com
   mitv.tracking.miui.com
   ```

### 方案二：Recovery 双清降级 + Root 深度精简

适用于希望获取 Root 权限并在 `/system/app` 中彻底固化或删减系统组件的高级用户（通常需先降级到 1.4.23 / 1.5.2 / 1.5.16 等早期版本）：

1. **解绑遥控器（防坑步骤）**：遥控器靠近盒子，同时按住 **主页键（Home）+ 菜单键（Menu）**，屏幕出现配对提示时**立刻拔掉盒子电源**。
2. **进入 Recovery**：插好 FAT32 U 盘，按住遥控器 **确认键 + 返回键** 不放，同时**接通电源**，直到出现 Recovery 界面。
3. **双清与卡刷**：执行 `wipe data/factory reset` 与 `wipe cache partition`，再选择外置存储/U盘升级；进入系统后第一时间断网或关闭自动更新。
4. **Root 与替换**：插上 USB 鼠标，安装旧版 KingRoot（如 4.8.0 / 4.9.6）获取 Root（或进一步脚本切换至 SuperSU），确认第三方桌面可用后再通过 RE 文件管理器备份或清理 `/system/app` 下无用桌面及广告组件。

### 方案三：改造 Android TV 国际版（GApps + Leanback）

社区流传的改造包（如 GitHub [`sfedotoff/mdz18aa_int`](https://github.com/sfedotoff/mdz18aa_int) 及 ZNDS/4PDA 的 `1.5.2` / `1.5.33` / `1.5.93` 魔改包）可将国内 MIUI TV 改为带 Google Play 服务的 Leanback Android TV 界面：
- U 盘根目录需按说明直接存放 `MDZ18AA_xxx` 文件夹，不能多嵌套一层目录；
- 常见 `0_APPS` 流程会依次安装隐藏设置（切换英文防脚本编码报错）、KingRoot 与 `SManager` 执行 `SuperSU.sh` / `GappsTV.sh`；
- **限制**：底层**依然是 Android 5.1**（无法跑只支持 Android 8+ 的新版应用），且国内使用 Google 服务和语音搜索需要路由端具备国际网络环境。

### 方案四：MTK 底层线刷救砖（SP Flash Tool / mtkclient）

仅在误删核心系统文件或刷机断电导致无法进入 Recovery 时使用：
- 需准备 **MTK USB VCOM 驱动**、双公头 USB 数据线、`MT8693_Android_scatter.txt` 线刷散包，配合 **SP Flash Tool** 或开源工具 **mtkclient** 刷入；
- 彻底死砖时部分维修方案需拆机短接主板测试点触发 BROM 握手，非专业人员不建议自行尝试。

---

## 五、常用开源影视/桌面软件兼容性调研

针对“老旧 Android 5.1 盒子还能装哪些活跃维护的桌面和影视客户端”，本次调研验证结果如下：

1. **CleanYourTV 桌面（`Gathin23/cleanyourtv`）**
   - **上游情况**：官方 `minSdk 26`（Android 8.0+），无法直接安装，且依赖 `java.time`、API 23–26 框架接口及 `cmd` 工具。
   - **适配结果**：通过开启 `coreLibraryDesugaring`、补齐 59 处 API 22 兼容，并修复小米无电视输入源固件下 `TvInputManager.getTvInputList()` 空指针崩溃后，**已成功在本机 Android 5.1 上稳定运行**（冷启动 `+458ms`）。
2. **其它原生支持 Android 5.0+ 的轻量桌面备选**
   - **FLauncher**（开源 Flutter 桌面，官方支持 Android 5.0+ / API 21）
   - **ATV Launcher**（轻量 TV 启动器，支持 Android 5.0+ / API 21）
   - **Projectivy Launcher**：新版已要求 Android 6.0+（API 23），仅 `v4.36` 及更早历史版本支持 Android 5.1。
3. **TVBox 系列客户端**
   - **`takagen99/Box`（包名 `com.github.tvbox.osc.tk`）**：实测其 `normal` 构建分支 `minSdkVersion` 仍为 **`21`（Android 5.0+）**，2026 年最新 `main` 分支源码编译的 `armeabi-v7a` 版本在小米盒子3增强版（Android 5.1）上可直接安装启动。
   - **`FongMi/TV`（影视）**：官方主线已要求 Android 7.0+（`minSdk 24`），`5.9.3` Release 已不提供 KitKat/5.1 资产包，老盒子更建议沿用 `takagen99/Box`。

---

## 六、实机验证与本次改造实战记录（`8.9.6.1538` / Android 5.1）

以下为连接一台真实小米盒子3增强版（`MiBOX3_PRO` / `8.9.6.1538`）通过 USB ADB 实测确认的一手结论：

### 1. ADB 权限边界实测（无 Root，`uid=2000`）

| 命令 | Android 5.1 实机结果 | 说明 |
| :--- | :--- | :--- |
| `pm disable-user --user 0 <pkg>` | ❌ `SecurityException` 拒绝 | Android 5.1 上壳用户无权限改组件启用状态 |
| `cmd ...` | ❌ 不存在 | `cmd` 二进制自 Android 7.0 才引入 |
| `pm hide <pkg>` / `pm unhide <pkg>` | ✅ **可用** | 可安全隐藏系统预装应用与小米原厂桌面 |
| `pm clear <pkg>` | ✅ **可用** | 清空应用数据与内部缓存 |
| `pm uninstall <pkg>` | ✅ **可用** | 卸载非系统应用，或卸载系统应用的 `/data/app` 更新包（回退至 `/system`） |
| `pm trim-caches 4G` | ✅ 可运行（需带 `K/M/G` 后缀） | 仅清理标准 `cache/`，对非标准数据目录无效 |

### 2. 存储空间“莫名爆满”排查与释放实测

在本次实测设备上，8GB eMMC（`/data` 分区 `5.4G`）初始仅剩 **`514.9M`**，MIUI 存储界面报警“其它占用 4310MB”。通过 ADB 排查发现：
- **根本原因**：此前机器上对 41 个自带/视频软件做过 **`pm hide`（隐藏）而非卸载**——它们依然以 `hidden=true` 留在系统里，其中 **32 个应用在 `/data/app/` 中仍占用了约 `795MB` APK**，并在 `/data/data/` 下保留了超过 **`1.4GB` 的残留视频缓存与数据库**（`pm trim-caches` 不会清理这些目录）。
- **清理措施**：
  1. 清理 `/sdcard` 下残留广告与旧视频缓存目录（`tad`、`ktcp_video`、`KTCPVideo`、`.system_ktcp`、`Android/data/com.xiaomi.tv.gallery`、`qcache`、`miad`、`log_cache`、`p2plog`、`temp` 等）。
  2. 对 15 个早已隐藏的非系统视频/多余应用执行 `pm clear` + `pm uninstall`（如 `com.duokan.videodaily`、`com.mitv.mivideoplayer`、`com.hongen.app.word.ott.vip`、`com.gitvdemo.video`、`com.newtv.cboxtv`、`com.ktcp.video`、`com.cibn.tv`、`com.sohuott.tv.vod.xiaomi` 等）。
  3. 对 17 个已隐藏但曾更新到 `/data/app/` 的系统应用执行 `pm clear` + `pm uninstall` 回退到只读 `/system`，再 `pm hide` 保持隐藏。
  4. 先启动验证 `com.gathin.tvhome/.MainActivity`（`cleanyourtv-android5`）可用后，对小米原厂桌面 `com.mitv.tvhome` 执行 `pm clear` + `pm uninstall`（清理 99.4MB 更新包）+ `pm hide`。
- **实测效果**：`/data` 可用空间从 **`514.9M` 提升至 `3.8G`**（共释放约 **`3.3 GB`**），按遥控器 Home 键直接稳定回到 `cleanyourtv` 桌面。

### 3. 日常使用与恢复备忘
- **进入小米原本设置**：短按右上角「设置」会打开 AOSP 原生设置；**长按遥控器「确认键」点击右上角「设置」→ 选择「原生设置」**即可打开小米原厂设置（`com.xiaomi.mitv.settings/.entry.MainActivity`）。
- **恢复小米原厂桌面**：
  ```bash
  adb shell pm unhide com.mitv.tvhome
  ```

---

## 七、参考资源

- **本项目（Android 5.1 桌面适配）**：[allanwxl/cleanyourtv-android5](https://github.com/allanwxl/cleanyourtv-android5)
- **上游桌面仓库**：[Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)
- **MDZ-18-AA 国际化与 GApps 补丁参考**：[sfedotoff/mdz18aa_int](https://github.com/sfedotoff/mdz18aa_int)
- **TVBox Android 5.0+ 分支参考**：[takagen99/Box](https://github.com/takagen99/Box)
- **社区讨论**：ZNDS 智能电视网、恩山无线论坛、4PDA、XDA Developers（检索 `MDZ-18-AA` / `kungfupanda`）
