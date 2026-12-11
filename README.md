# cleanyourtv-android5

> 本项目是 [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)（MIT License）的 **Android 5.1（API 22）兼容适配版** —— 为老旧 Android 5.1+ 电视盒子提供轻量、无广告、Apple TV 风格的极简桌面。
>
> 📋 [小米盒子3增强版（MDZ-18-AA）刷机方案与实机改造调研报告](docs/devices/xiaomi-mibox3-pro-mdz18aa.md)

上游仓库 `Gathin23/cleanyourtv` 要求 **Android 8.0 及以上（`minSdk 26`）**，在 Android 5.1 / 6.x / 7.x 老盒子上安装会报 `INSTALL_FAILED_OLDER_SDK`。本项目将启动器最低支持版本降至 **Android 5.1（`minSdk 22`）**，并修复了小米老固件上的系统服务兼容闪退问题。

---

## 实机截图

实测设备：**小米盒子3增强版**（`MDZ-18-AA` / `MiBOX3_PRO`，联发科 MT8693/MT8173，Android 5.1，MIUI TV `8.9.6.1538`，UI 分辨率 `1920×1080`）：

| 默认深色玻璃态界面 | 自定义 2K 原图 + 32 位真彩壁纸 |
| :---: | :---: |
| ![小米盒子3增强版默认界面](docs/screenshots/mibox3-pro-default.png) | ![小米盒子3增强版 2K 壁纸界面](docs/screenshots/mibox3-pro-wallpaper.png) |

---

## 相对上游的主要改动

1. **降低系统版本门槛并开启 Java 8 脱糖**（`launcher/app/build.gradle`）
   - 将 `minSdk` 从 `26` 调整为 **`22`（Android 5.1+）**，`targetSdk` 保持 `34`。
   - 启用 `coreLibraryDesugaringEnabled true`（`com.android.tools:desugar_jdk_libs:2.1.4`），兼容 `java.time.*`、`String.join`、`Map.computeIfAbsent`、`Collection.removeIf` 等 Java 8 标准库调用。
   - 显式引入 `androidx.core:core:1.13.1`。
2. **解决全部 59 处 Android Lint `[NewApi]` 兼容问题（API 23–26）**
   - **图像与壁纸**：为 `ClockScene.java`、`WallpaperPlayer.java` 中的 `ColorSpace.get(Named.SRGB)` 与 `Bitmap.Config.HARDWARE` 增加 `SDK_INT >= 26` 版本判断；将 `WallpaperCaptions.java` 的 `Files.readAllLines` 替换为 `BufferedReader`。
   - **字体与顶部胶囊图标着色**：将 `UiFont.java` 的 `Resources.getFont()` 替换为 `ResourcesCompat.getFont()`；把 `android:drawableTint` 拆分到 `res/values-v23/styles.xml`，并在 `MainActivity.java` 中通过 `DrawableCompat` 兼容 Android 5.1 顶部按钮图标的焦点变色。
   - **系统服务与回调兼容**：在 `GuardKeep.java`、`GuardRevival.java`、`HomeKeyService.java`、`ServiceRepair.java`、`OpenOnStart.java`、`RemoteKeys.java`、`VolumeKeys.java` 和 `MainActivity.java` 中替换 `getSystemService(Class)` 与 `checkSelfPermission`，并为 `ConnectivityManager`、`Configuration.locale`、`UserManager.isUserUnlocked()`、`PackageManager.getChangedPackages()`、`TvInputInfo`、`forceHasOverlappingRendering()` 补充低版本兜底逻辑。
3. **修复小米 Android 5.1 固件启动闪退**（`MainActivity.java`）
   - 在没有电视调谐器 / HDMI-IN 的纯网络机顶盒（如 `MiBOX3_PRO` Android 5.1）上，`getSystemService(TV_INPUT_SERVICE)` 返回的 `TvInputManager` 内部底层服务 `ITvInputManager` 为 `null`，原版代码在 `onResume` 中直接调用 `tim.getTvInputList()` 会抛出 `NullPointerException` 闪退。现已通过 `safeTvInputList` 与回调异常保护解决。

---

## 实测兼容设备

| 设备名称 | 型号 / 代号 | 处理器 | 系统版本 | 实测情况 |
| :--- | :--- | :--- | :--- | :--- |
| 小米盒子3增强版 | `MDZ-18-AA` / `MiBOX3_PRO`（`kungfupanda`） | MT8693（`mt8173`） | Android 5.1（`8.9.6.1538`） | 冷启动 `+458ms`、应用正常打开、32 位 `ARGB_8888` 2K 壁纸、Home 键默认桌面接管、正常进入小米原生设置 |

---

## 编译与安装指南（Android 5.1+）

### 1. 使用 Docker 编译 APK（无需本机配置 Android SDK）

```bash
tools/docker-build.sh launcher testReleaseUnitTest lintRelease assembleRelease
```

编译生成的 APK 位于：
`launcher/app/build/outputs/apk/release/app-release.apk`

### 2. 通过 ADB 安装测试

> **Android 5.1 / 6.x 重要提醒**：请**不要**直接在 Android 5.1 盒子上运行原仓库自带的 `launcher/build-and-install.sh`。该脚本使用了 Android 7.0 才引入的 `cmd` 命令以及在 MIUI 5.1 上会被 `SecurityException` 拒绝的 `pm disable-user`。请改用以下手动 ADB 命令安装：

```bash
# 1. 先作为普通应用安装测试（保留原厂桌面，安全可回退）
adb install -r launcher/app/build/outputs/apk/release/app-release.apk

# 2. 启动桌面确认在电视上运行正常
adb shell am start -W -n com.gathin.tvhome/.MainActivity
```

### 3. （可选）在小米盒子3增强版上设为默认桌面

确认新桌面稳定可用后，可以隐藏小米原厂 PatchWall 桌面，使按遥控器 **Home 键**直接返回 `cleanyourtv`：

```bash
adb shell pm hide com.mitv.tvhome
```

如需随时恢复小米原厂桌面，执行：

```bash
adb shell pm unhide com.mitv.tvhome
```

---

## 自定义高清壁纸与 32 位真彩色

为避免聊天软件或传图工具自动压缩画质，并启用 **32 位 `ARGB_8888` 真彩色**解码（替代默认的 16 位 `RGB_565`，建议 2GB 及以上内存盒子开启）：

1. 直接通过 ADB 无损推送 `1920×1080` 或 `2560×1440` 原图：
   ```bash
   adb shell mkdir -p /sdcard/Android/data/com.gathin.tvhome/files
   adb push your-wallpaper.jpg /sdcard/Android/data/com.gathin.tvhome/files/wallpaper.jpg
   ```
2. 推送开启真彩色的 `config.json`：
   ```json
   {
     "wallpaper": true,
     "wallpaper_true_color": true
   }
   ```
   ```bash
   adb push config.json /sdcard/Android/data/com.gathin.tvhome/files/config.json
   adb shell am force-stop com.gathin.tvhome
   adb shell am start -n com.gathin.tvhome/.MainActivity
   ```

更多主题配置项可参考 [themes/README.md](themes/README.md) 与 [docs/switches.md](docs/switches.md)。

---

## 小米盒子使用小贴士（`MDZ-18-AA`）

- **如何打开小米原本的设置**：
  - **短按**右上角「设置」按钮会打开 Android 原生设置（`com.android.settings/.Settings`）。
  - **长按遥控器「确认键（OK）」** 点击右上角「设置」，在弹出菜单中选择 **「原生设置」**，即可直接打开小米盒子原厂设置（`com.xiaomi.mitv.settings/.entry.MainActivity`）。
- **Android 5.1 精简与空间清理**：
  - 小米国内版 Android 5.1 固件的 ADB Shell 通常无法执行 `pm disable-user`，但可以使用 `pm hide <包名>`、`pm clear <包名>` 与 `pm uninstall <包名>` 清理已隐藏视频应用及冗余缓存（详情见 [小米盒子3增强版调研报告](docs/devices/xiaomi-mibox3-pro-mdz18aa.md)）。

---

## 开源协议与致谢

- 上游项目：**[Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)**
- 开源协议：**MIT License**，详见 [LICENSE](LICENSE)
- 内置 Outfit 字体遵循 **SIL Open Font License 1.1**，详见 [launcher/FONT-LICENSE-OFL.txt](launcher/FONT-LICENSE-OFL.txt)
