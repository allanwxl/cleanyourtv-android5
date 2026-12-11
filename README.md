# cleanyourtv-android5

> **Android 5.1 (API 22) Backport** of [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) (MIT License) — a lightweight, ad-free, Apple TV-style launcher for legacy Android 5.1+ TV boxes.
>
> 小米盒子3增强版（`MDZ-18-AA`）等老旧 Android 5.1 电视盒子可用的极简无广告 TV 桌面（`minSdk 22`）。
>
> 📄 [简体中文说明 (README.zh-CN.md)](README.zh-CN.md) · 📋 [小米盒子3增强版（MDZ-18-AA）刷机方案与实机改造调研报告（中文）](docs/devices/xiaomi-mibox3-pro-mdz18aa.md)

Upstream `Gathin23/cleanyourtv` targets **Android 8.0+ (`minSdk 26`)**, so installing it on Android 5.1 / 6.x / 7.x devices fails with `INSTALL_FAILED_OLDER_SDK`. This fork backports the launcher down to **Android 5.1 (`minSdk 22`)** and fixes firmware-specific crashes on legacy Xiaomi boxes.

---

## Real Device Screenshots（实机截图）

Tested on **Xiaomi Mi Box 3 Enhanced** (`MDZ-18-AA` / `MiBOX3_PRO`, MediaTek MT8693/MT8173, Android 5.1, MIUI TV `8.9.6.1538`, `1920×1080` UI):

| Default Dark Glass UI（默认深色玻璃态界面） | Custom 2K True-Color Wallpaper（2K 原图 + 32 位真彩壁纸） |
| :---: | :---: |
| ![Default UI on Mi Box 3 Enhanced](docs/screenshots/mibox3-pro-default.png) | ![Custom 2K Wallpaper on Mi Box 3 Enhanced](docs/screenshots/mibox3-pro-wallpaper.png) |

---

## What Changed vs. Upstream

Compared with upstream `Gathin23/cleanyourtv`:

1. **Lowered `minSdk` to 22 (Android 5.1) + Java 8 Desugaring** (`launcher/app/build.gradle`)
   - Changed `minSdk` from `26` to `22` (keeping `targetSdk 34`).
   - Enabled `coreLibraryDesugaringEnabled true` (`com.android.tools:desugar_jdk_libs:2.1.4`) to support `java.time.*`, `String.join`, `Map.computeIfAbsent`, `Collection.removeIf`, etc. on Android 5.1.
   - Added explicit `androidx.core:core:1.13.1` dependency.
2. **Resolved All 59 Lint `[NewApi]` Compatibility Issues (API 23–26)**
   - **Graphics & Wallpapers**: Guarded `ColorSpace.get(Named.SRGB)` and `Bitmap.Config.HARDWARE` in `ClockScene.java` and `WallpaperPlayer.java` (`SDK_INT >= 26`); replaced `Files.readAllLines` in `WallpaperCaptions.java` with `BufferedReader`.
   - **Fonts & Top Pill Tinting**: Replaced `Resources.getFont()` in `UiFont.java` with `ResourcesCompat.getFont()`; moved `android:drawableTint` to `res/values-v23/styles.xml` and added `DrawableCompat` compound-drawable tinting in `MainActivity.java` so top-bar pill icons follow focus colors properly on API 22.
   - **System Services & Callbacks**: Replaced `getSystemService(Class)` and `checkSelfPermission` with API-compatible calls across `GuardKeep.java`, `GuardRevival.java`, `HomeKeyService.java`, `ServiceRepair.java`, `OpenOnStart.java`, `RemoteKeys.java`, `VolumeKeys.java`, and `MainActivity.java`; added pre-24 fallbacks for `ConnectivityManager`, `Configuration.locale`, `UserManager.isUserUnlocked()`, `PackageManager.getChangedPackages()`, `TvInputInfo`, and `forceHasOverlappingRendering()`.
3. **Fixed Legacy Xiaomi Android 5.1 Runtime Crash** (`MainActivity.java`)
   - On streaming boxes without TV tuner/HDMI-IN (such as `MiBOX3_PRO` Android 5.1), `getSystemService(TV_INPUT_SERVICE)` returns a non-null `TvInputManager` whose underlying `ITvInputManager` service is `null`, causing `tim.getTvInputList()` in `onResume` to crash with `NullPointerException`. Wrapped `TvInputManager` list queries and callback registration in safe guards (`safeTvInputList`).

---

## Verified Device

| Device | Model / Codename | SoC | Android / Build | Verified Features |
| :--- | :--- | :--- | :--- | :--- |
| Xiaomi Mi Box 3 Enhanced（小米盒子3增强版） | `MDZ-18-AA` / `MiBOX3_PRO` (`kungfupanda`) | MT8693 (`mt8173`) | Android 5.1 (`8.9.6.1538`) | Cold start (`+458ms`), app launching, 32-bit `ARGB_8888` 2K wallpaper, `KEYCODE_HOME` default Home takeover, Xiaomi stock Settings access |

---

## Build & Install (Android 5.1+)

### 1. Build APK with Docker (No local Android SDK required)

```bash
tools/docker-build.sh launcher testReleaseUnitTest lintRelease assembleRelease
```

The built APK lands at:
`launcher/app/build/outputs/apk/release/app-release.apk`

### 2. Install via ADB

> **Important for Android 5.1 / 6.x**: Do **not** run `launcher/build-and-install.sh` directly on Android 5.1 — that script uses `cmd` (introduced in Android 7.0) and `pm disable-user` (which MIUI TV 5.1 rejects with `SecurityException`). Install manually via `adb` instead:

```bash
# 1. Install as a normal app first (keeps stock launcher intact for safe testing)
adb install -r launcher/app/build/outputs/apk/release/app-release.apk

# 2. Launch and verify it works on your TV
adb shell am start -W -n com.gathin.tvhome/.MainActivity
```

### 3. (Optional) Set as Default Home on Xiaomi Mi Box 3 Enhanced

Once you have verified the launcher runs properly on your box, you can hide the stock Xiaomi PatchWall launcher so pressing **Home** goes straight to `cleanyourtv`:

```bash
adb shell pm hide com.mitv.tvhome
```

To restore the stock Xiaomi launcher at any time:

```bash
adb shell pm unhide com.mitv.tvhome
```

---

## Custom High-Res Wallpaper & 32-Bit True Color

To avoid image compression from chat/transfer tools and enable 32-bit `ARGB_8888` decoding (instead of the default 16-bit `RGB_565`, recommended on 2GB+ RAM boxes like `MDZ-18-AA`):

1. Push your uncompressed `1920×1080` or `2560×1440` image directly via ADB:
   ```bash
   adb shell mkdir -p /sdcard/Android/data/com.gathin.tvhome/files
   adb push your-wallpaper.jpg /sdcard/Android/data/com.gathin.tvhome/files/wallpaper.jpg
   ```
2. Push a `config.json` enabling 32-bit true color:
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

More theme keys and customization guides are documented in [themes/README.md](themes/README.md) and [docs/switches.md](docs/switches.md).

---

## Tips for Xiaomi Boxes (`MDZ-18-AA`)

- **Open Stock Xiaomi Settings（打开小米原厂设置）**:
  - **Short-press OK** on the top-right `Settings` (`设置`) pill opens Android's AOSP Settings (`com.android.settings/.Settings`).
  - **Long-press OK** on the `Settings` (`设置`) pill and choose **Native settings（原生设置）** to open Xiaomi's stock Settings (`com.xiaomi.mitv.settings/.entry.MainActivity`).
- **Debloat / Freeing Storage on Android 5.1**:
  - Many China-market Xiaomi builds reject `pm disable-user` over ADB (`SecurityException`), while `pm hide <pkg>` / `pm clear <pkg>` / `pm uninstall <pkg>` work for hiding or cleaning redundant preinstalled apps.

---

## License & Credits

- Upstream project: **[Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)**
- Licensed under the **MIT License** — see [LICENSE](LICENSE).
- Bundled Outfit typeface licensed under the **SIL Open Font License 1.1** — see [launcher/FONT-LICENSE-OFL.txt](launcher/FONT-LICENSE-OFL.txt).
