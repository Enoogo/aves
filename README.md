> **Enoogo 像素放大版 · [下载 APK](https://github.com/Enoogo/aves/releases/latest)**
>
> 已安装 `com.enoogo.aves` 的用户可直接覆盖更新，无需卸载或清除数据。大多数安卓手机选择 `arm64-v8a`。下方商店链接指向上游原版。

<div align="center">

<img src="https://raw.githubusercontent.com/deckerst/aves/develop/aves_logo.svg" alt='Aves logo' width="200" />

## Aves

[ˈaː.ves]

![Version badge][Version badge]
![Build badge][Build badge]

Aves is a gallery and metadata explorer app. It is built for Android, with Flutter.

[<img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png"
      alt='Get it on Google Play'
      height="80">](https://play.google.com/store/apps/details?id=deckers.thibault.aves&pcampaignid=pcampaignidMKT-Other-global-all-co-prtnr-py-PartBadge-Mar2515-1)
[<img src="https://gitlab.com/IzzyOnDroid/repo/-/raw/master/assets/IzzyOnDroid.png"
      alt='Get it on IzzyOnDroid'
      height="80">](https://apt.izzysoft.de/fdroid/index/apk/deckers.thibault.aves)
[<img src="https://raw.githubusercontent.com/deckerst/common/main/assets/obtainium-badge-english.png"
      alt='Get it on Obtainium'
      height="80">](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/deckerst/aves)
[<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
      alt='Get it on F-Droid'
      height="80">](https://f-droid.org/packages/deckers.thibault.aves.libre)
[<img src="https://raw.githubusercontent.com/deckerst/common/main/assets/get-it-on-github.png"
      alt='Get it on GitHub'
      height="80">](https://github.com/deckerst/aves/releases/latest)


[Compare versions](https://github.com/deckerst/aves/wiki/App-Versions)
      
<div align="left">

## Features

Aves can handle all sorts of images and videos, including your typical JPEGs and MP4s, but also more exotic things like **multi-page TIFFs, SVGs, old AVIs and more**!

It scans your media collection to identify **motion photos**, **panoramas** (aka photo spheres), **360° videos**, as well as **GeoTIFF** files.

**Navigation and search** is an important part of Aves. The goal is for users to easily flow from albums to photos to tags to maps, etc.

Aves integrates with Android (including Android TV) with features such as **widgets**, **app shortcuts**, **screen saver** and **global search** handling. It also works as a **media viewer and picker**.

## Screenshots

<div align="center">

[<img src="https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/readme/en/1.png"
      alt='Collection screenshot'
      width="130" />](https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/play/en/1.png)
[<img
      src="https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/readme/en/2.png"
      alt='Image screenshot'
      width="130" />](https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/play/en/2.png)
[<img
      src="https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/readme/en/5.png"
      alt='Stats screenshot'
      width="130" />](https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/play/en/5.png)
[<img
      src="https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/readme/en/3.png"
      alt='Info (basic) screenshot'
      width="130" />](https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/play/en/3.png)
[<img
      src="https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/readme/en/4.png"
      alt='Info (metadata) screenshot'
      width="130" />](https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/play/en/4.png)
[<img
      src="https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/readme/en/6.png"
      alt='Countries screenshot'
      width="130" />](https://raw.githubusercontent.com/deckerst/aves_extra/main/screenshots/play/en/6.png)

<div align="left">

## Changelog

The list of changes for past and future releases is available [here](https://github.com/deckerst/aves/blob/develop/CHANGELOG.md).

## Permissions

| Purpose                       | Permission                                                                                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Media collection read access  | READ_MEDIA_IMAGES<br>READ_MEDIA_VIDEO<br>READ_MEDIA_VISUAL_USER_SELECTED<br>ACCESS_MEDIA_LOCATION                                                      |
| Media collection write access | MANAGE_MEDIA                                                                                                                                           |
| Media scan service feedback   | FOREGROUND_SERVICE<br>FOREGROUND_SERVICE_MEDIA_PROCESSING<br>POST_NOTIFICATIONS<br>ACCESS_NETWORK_STATE<br>ACCESS_WIFI_STATE<br>RECEIVE_BOOT_COMPLETED |
| Map view, geocoder, C2PA TSA  | INTERNET                                                                                                                                               |
| Wallpaper setting             | SET_WALLPAPER                                                                                                                                          |
| Vault lock                    | USE_BIOMETRIC<br>USE_FINGERPRINT                                                                                                                       |
| Keeping screen on             | WAKE_LOCK                                                                                                                                              |

## Contributing

### Issues

[Bug reports](https://github.com/deckerst/aves/issues/new?assignees=&labels=type%3Abug&template=bug_report.yml&title=) and [feature requests](https://github.com/deckerst/aves/issues/new?assignees=&labels=type%3Afeature&template=feature_request.yml&title=) are welcome, but read the [guidelines](https://github.com/deckerst/aves/issues/234) first. If you have questions, check out the [discussions](https://github.com/deckerst/aves/discussions).

### Code

At this stage this project does *not* accept PRs.

### Translations

Translations are powered by [Weblate](https://hosted.weblate.org/engage/aves/) and the effort of wonderfully generous volunteers.
<a href="https://hosted.weblate.org/engage/aves/">
<img src="https://hosted.weblate.org/widgets/aves/-/multi-auto.svg" alt="Translation status" />
</a>

If you want to translate this app in your language and share the result, [there is a guide](https://github.com/deckerst/aves/wiki/Contributing-to-Translations).

### Donations

Some users have expressed the wish to financially support the project. Thanks! ❤️

[<img src="https://raw.githubusercontent.com/deckerst/common/main/assets/paypal-badge-cropped.png"
      alt='Donate with PayPal'
      height="40">](https://www.paypal.com/donate/?hosted_button_id=RWKQ4J7D8USX6)
[<img src="https://liberapay.com/assets/widgets/donate.svg"
      alt='Donate using Liberapay'
      height="40">](https://liberapay.com/deckerst/donate)

## Project Setup

Before running or building the app, update the dependencies for the desired flavor:
```
# scripts/apply_flavor_play.sh
```

To build the project, create a file named `<app dir>/android/key.properties`. It should contain a reference to a keystore for app signing, and other necessary credentials. See [key_template.properties](https://github.com/deckerst/aves/blob/develop/android/key_template.properties) for the expected keys.

To run the app:
```
# ./flutterw run -t lib/main_play.dart --flavor play
```

To debug the app Kotlin code, if attaching the debugger from Android Studio fails:
1) open `android` folder in Android Studio,
2) `Edit Configurations...`,
3) select configuration `app`,
4) select tab `Debugger`
5) select tab `LLDB Post Attach Commands`
6) add:
```
process handle SIGSEGV --pass true --stop false --notify true
```

## Certificate Fingerprint

```
Owner: CN=Thibault Deckers
Issuer: CN=Thibault Deckers
Serial number: 12957861
Valid from: Wed Dec 07 08:07:30 CET 2016 until: Sun Dec 01 08:07:30 CET 2041
Certificate fingerprints:
         SHA1: 59:A5:00:13:FA:7A:2F:97:91:1B:52:D6:81:CA:FA:EB:F8:35:05:E8
         SHA256: F4:79:47:27:E4:54:16:D8:7C:48:71:38:29:2B:70:9F:11:D1:CD:7D:AB:55:84:D8:C6:85:7D:92:E0:66:60:4B
```
SHA1: 
```text
59:A5:00:13:FA:7A:2F:97:91:1B:52:D6:81:CA:FA:EB:F8:35:05:E8
```
SHA256:
```text
F4:79:47:27:E4:54:16:D8:7C:48:71:38:29:2B:70:9F:11:D1:CD:7D:AB:55:84:D8:C6:85:7D:92:E0:66:60:4B
```

[Version badge]: https://img.shields.io/github/v/release/deckerst/aves?include_prereleases&sort=semver
[Build badge]: https://img.shields.io/github/actions/workflow/status/deckerst/aves/quality-check.yml?branch=develop

## Enoogo pixel-preserving zoom

这个版本只调整了栅格图片查看器的放大采样方式。显示尺寸超过原始像素尺寸时，查看器使用最近邻采样，因此放大后可以直接看到清晰的像素格子。缩小图片时仍沿用 Aves 原有的自适应采样质量。

相关改动位于 `lib/widgets/viewer/visual/raster.dart` 的 `FilterQuality` 选择逻辑中。应用的其他查看、编辑和媒体功能没有改动。

### 实际效果

下面的截图来自构建后的 APK。左图是相册中的测试图，右图是放大后的查看器画面，可以看到像素边缘保持锐利。

<div align="center">

<img src="Pictures/gallery-pixel-grid.png" alt="Aves 相册中的像素测试图" width="240" />
<img src="Pictures/zoomed-pixel-grid.png" alt="Aves 放大后的像素格效果" width="240" />

</div>

### 扫描修复与安装

[1.15.14-enoogo.2](https://github.com/Enoogo/aves/releases/tag/1.15.14-enoogo.2) 修复了上一版后台任务一直显示 **Scanning media** 的问题。旧包混用了 Play 的错误报告组件和 Izzy 的 Android 配置，导致扫描服务初始化失败。修复版采用 Izzy 的本地日志组件。

每台设备只需安装一个 APK。应用 ID 为 `com.enoogo.aves`，可与原版共存。为支持覆盖更新，沿用上一版的本地调试签名。上文的证书指纹属于上游原版。

| 设备 | APK 架构 |
| --- | --- |
| 大多数安卓手机和平板 | `arm64-v8a` |
| 32 位 ARM 设备 | `armeabi-v7a` |
| x86-64 安卓设备和模拟器 | `x86_64` |

### 构建本仓库的 Izzy 分包

使用项目指定的 Flutter 3.50.3。先按 [签名配置模板](android/key_template.properties) 在本地准备自己的签名，再从仓库根目录运行以下命令。第一步会把 Izzy 的依赖清单和锁文件复制到根目录。

```bash
scripts/apply_flavor_izzy.sh
./flutterw build apk --release --flavor izzy -t lib/main_izzy.dart --split-per-abi --no-pub
```
