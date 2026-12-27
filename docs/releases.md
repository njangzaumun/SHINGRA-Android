[SHINGRA](../README.md) · [မြန်မာ](guide-my.md) · [English](guide-en.md) · [Help](../SUPPORT.md)

# ဗားရှင်းမှတ်တမ်းနဲ့ ဖိုင်စစ်ဆေးနည်း · Releases

## 7.4 · 27 December 2026

**[SHINGRA-Android-7.4.apk](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-7.4.apk)** · [SHA-256 file](../downloads/SHINGRA-Android-7.4.apk.sha256) · [Update metadata](../downloads/latest.json)

**ပထမဆုံးဖွင့်ချိန်** Android 13 နဲ့အထက်မှာ အသိပေးချက်ခွင့် တောင်းလာရင် **Allow** တစ်ကြိမ်နှိပ်ပါ။ အရင်က ခွင့်ပြုပြီးသားဆိုရင် ထပ်မမေးပါဘူး။ Android 8–12 မှာ အဲဒီခွင့်ပြုချက်မေးခွန်း မပေါ်ပါ။ အကောင့်ဝင်ပြီး အသိပေးချက်ခွင့်ရှိတာနဲ့ နောက်ကွယ်မှာ ဖုန်းနဲ့စာ ဝင်နိုင်ဖို့ အလိုအလျောက် ချိတ်ပေးပါတယ်။

- Tap **Allow** once when prompted on Android 13+. Background call and message registration starts as soon as the signed-in account and notification permission are both available.
- Reopening the app, signing in again or upgrading with an existing grant skips the setup dialog. The app respects a previous Stop or denial.
- Camera, microphone and optional full-screen behavior remain separate. [Notification help](../SUPPORT.md#calls)

| Release detail | Value |
| --- | --- |
| App | SHINGRA 7.4 · version code 740 |
| Package | `com.dailyfreevpn.shingra.mobile` |
| File size | 35,284,944 bytes · 35.28 MB |
| Android | 8.0 or newer · API level 26+ |
| Architectures | arm64-v8a · armeabi-v7a · x86_64 |
| Delivery | Signed APK for direct download · limited distribution |

### စစ်ဆေးထားသည့်အတိုင်းအတာ · Test coverage

All 86 automated tests passed and Android lint reported no issues. On an Android 14 emulator, the signed 7.3 to 7.4 update and a clean launch were tested with the system permission dialog. A separate test build used an isolated account and local server to check automatic connection, messages and calls after swiping the app out of Recents. With the screen locked, a video call opened the incoming call screen. During the transition to sleep Android also showed a call notification instead of opening the full screen on one attempt. Firebase accepted validation requests for messages, voice and video calls without contacting any device. Firebase delivery, sound and manufacturer power policies still need checks on physical devices.

Android 14 စမ်းသပ်စက်မှာ ခွင့်ပြုတာ၊ ငြင်းတာ၊ ပြန်ဖွင့်တာနဲ့ အပ်ဒိတ်တင်တာကို စစ်ထားပါတယ်။ Firebase ကလည်း စာ၊ အသံဖုန်းနဲ့ ဗီဒီယိုဖုန်းအတွက် ပေးပို့မယ့် အချက်အလက်ပုံစံတွေကို လက်ခံပါတယ်။ Recent Apps ကနေ ဆွဲပိတ်ပြီးနောက် စမ်းသပ်အကောင့်မှာ စာနဲ့ ဖုန်းဝင်ပါတယ်။ မျက်နှာပြင် ပိတ်နေဆဲအချိန်မှာတော့ တစ်ကြိမ် ဖုန်းအဝင်အသိပေးချက်ပဲ ပေါ်ခဲ့ပါတယ်။ ဖုန်းအစစ်အတွက် Firebase ကနေ အမှန်တကယ်ရောက်ရှိမှုနဲ့ ဖုန်းမြည်သံကို စစ်ဖို့ ကျန်ပါတယ်။

### ဖိုင်စစ်ဆေးရန် · Verify the download

ဖိုင်ရဲ့ SHA-256 နဲ့ လက်မှတ်ရဲ့ SHA-256 က သီးခြားတန်ဖိုးတွေပါ။ သက်ဆိုင်တဲ့ တန်ဖိုးနဲ့ တိုက်စစ်ပါ။ မတူရင် မထည့်သွင်းဘဲ [သီးသန့်ဆက်သွယ်ပါ](../SECURITY.md)။

**APK SHA-256** · identifies the exact 7.4 file

```text
90e9cbb8563629bc618857795a1cb70176b725c3dbfdc725dcab6cb85e539358
```

**Signing certificate SHA-256** · identifies the signing certificate used by the mobile releases from 2.1 through 7.4

```text
3f0f4c1a089510b70f7d06feeb3637ebc0ff3e3c13f6d1c2e98c0e4bd3f18208
```

On Linux, save the APK and its `.sha256` file in the same folder. Run the following command in that folder. Look for **OK**.

```sh
sha256sum -c SHINGRA-Android-7.4.apk.sha256
```

With [Android SDK Build Tools](https://developer.android.com/tools/apksigner), check the signature and compare the signer certificate SHA-256 digest above with a trusted copy of the fingerprint.

```sh
apksigner verify --verbose --print-certs SHINGRA-Android-7.4.apk
```

A file checksum can detect a changed download. Installation approval is separate. If your phone asks for developer verification, see [device authorization](../SUPPORT.md#installation).

## ဗားရှင်းဟောင်းများ · Archive

အသစ်ထည့်သွင်းဖို့ အပေါ်က 7.4 ကို ရွေးပါ။ အောက်ပါလင့်ခ်တွေက ယခင်ထုတ်ဝေခဲ့တဲ့ ဗားရှင်းတွေပါ။

For new installations and calls, use **7.4** above. The older GitHub Releases entries cover legacy versions.

| Version | Availability | What to expect |
| --- | --- | --- |
| **Mobile 7.3** | [7.3 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-7.3.apk) · [Checksum](../downloads/SHINGRA-Android-7.3.apk.sha256) | Background notifications and lock-screen call controls. |
| **Mobile 7.2** | [7.2 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-7.2.apk) · [Checksum](../downloads/SHINGRA-Android-7.2.apk.sha256) | Full-screen foreground calls and a fix for the crash on Answer. |
| **Mobile 7.1** | [7.1 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-7.1.apk) · [Checksum](../downloads/SHINGRA-Android-7.1.apk.sha256) | Update to 7.4 before placing or answering calls. |
| **Mobile 7.0** | [7.0 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-7.0.apk) · [Checksum](../downloads/SHINGRA-Android-7.0.apk.sha256) | Native Android with optional private text and manual settings sync. |
| **Mobile 6.1.1** | [6.1.1 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-6.1.1.apk) · [Checksum](../downloads/SHINGRA-Android-6.1.1.apk.sha256) | Use the current release for new account registration. |
| **Mobile 6.1** | [6.1 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-6.1.apk) · [Checksum](../downloads/SHINGRA-Android-6.1.apk.sha256) | Sign-in methods, push status and Page management. |
| **Mobile 6.0** | [6.0 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-6.0.apk) · [Checksum](../downloads/SHINGRA-Android-6.0.apk.sha256) | Native Android client with adaptive phone and tablet layouts. |
| **Mobile 5.0** | [5.0 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-5.0.apk) · [Checksum](../downloads/SHINGRA-Android-5.0.apk.sha256) | Native live streams, video editing and group calls. |
| **Mobile 4.0** | [4.0 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-4.0.apk) · [Checksum](../downloads/SHINGRA-Android-4.0.apk.sha256) | Native direct calls and media tools. |
| **Mobile 3.0.1** | [3.0.1 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-3.0.1.apk) · [Checksum](../downloads/SHINGRA-Android-3.0.1.apk.sha256) | Previous client with embedded browser features. |
| **Mobile 3.0** | [3.0 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-3.0.apk) · [Checksum](../downloads/SHINGRA-Android-3.0.apk.sha256) | Feed, Reels, chat, profiles and publishing. |
| **Mobile 2.2** | [2.2 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-2.2.apk) · [Checksum](../downloads/SHINGRA-Android-2.2.apk.sha256) | WebView client with native text mode. Use the 7.4 update. |
| **Mobile 2.1** | [2.1 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-2.1.apk) · [Checksum](../downloads/SHINGRA-Android-2.1.apk.sha256) | Same application ID and certificate as 2.2. |
| **Native 2.0** | [2.0 APK](https://github.com/njangzaumun/SHINGRA-Android/releases/download/v2.0/SHINGRA-Native-2.0.apk) · [Details](https://github.com/njangzaumun/SHINGRA-Android/releases/tag/v2.0) | Android 8+ native Feed, Reels, Chats, Activity and Profile. Sign in again after upgrading. |
| **1.1** | [Pre-release details](https://github.com/njangzaumun/SHINGRA-Android/releases/tag/v1.1) · [1.1 APK](https://github.com/njangzaumun/SHINGRA-Android/releases/download/v1.1/SHINGRA-Android.apk) | Android 8+ web client. The 74,643-byte download uses Android System WebView to load the site. |

- Android package for 1.1 and 2.0 — `com.dailyfreevpn.shingra`
- **2.0 APK SHA-256** — `c17421ca107b8799961d7b9fd56d7d882c846710a10c0eb21d5d433baaaabaad`
- **1.1 APK SHA-256** — `a1e3c20c10f60d1cf1757d58fec01588cf68dfb6d2dada4552544fed571731d1`
- **1.1 and 2.0 signing certificate SHA-256** — `83483524273907b1e2fc9bb3c16f97cf5cf185abc4fb8028152bdecaacaf8d5f`
