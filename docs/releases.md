[SHINGRA](../README.md) · [မြန်မာ](guide-my.md) · [English](guide-en.md) · [Help](../SUPPORT.md)

# ဗားရှင်းမှတ်တမ်းနဲ့ ဖိုင်စစ်ဆေးနည်း · Releases

## 7.2 · 27 December 2026

**[SHINGRA-Android-7.2.apk](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-7.2.apk)** · [SHA-256 file](../downloads/SHINGRA-Android-7.2.apk.sha256) · [Update metadata](../downloads/latest.json)

**7.1 သုံးသူတွေ အပ်ဒိတ်တင်ပေးပါ။** ဖုန်းကိုင်တဲ့အခါ အက်ပ်ပိတ်သွားနိုင်တဲ့ ပြဿနာကို ပြင်ထားပါတယ်။ ဖုန်းဝင်လာချိန် အက်ပ်ဖွင့်ထားရင် မျက်နှာပြင်အပြည့်ပေါ်ပြီး Android နဲ့ ဝဘ်အကြား ခေါ်ဆိုမှုစတင်ပုံကိုလည်း ပြင်ထားပါတယ်။

- Fixed a failure when starting the call engine that could close the app on **Answer**.
- Added a full-screen incoming caller view while the app is open and call actions in Android 12+ notifications when alerts are allowed.
- Improved Android–web connection setup and resuming a call after permission prompts.

| Release detail | Value |
| --- | --- |
| App | SHINGRA 7.2 · version code 720 |
| Package | `com.dailyfreevpn.shingra.mobile` |
| File size | 35,280,097 bytes · 35.28 MB |
| Android | 8.0 or newer · API level 26+ |
| Architectures | arm64-v8a · armeabi-v7a · x86_64 |
| Delivery | Signed APK for direct download · limited distribution |

### စစ်ဆေးထားသည့်အတိုင်းအတာ · Test coverage

The signed update from 7.1 to 7.2 installed on an Android 14 emulator. The installed release initialized its call engine and created audio and video tracks. All 73 Android and JVM tests passed.

A separate test build exchanged voice and video in both directions with Firefox using test accounts, simulated media, the web app’s signaling code and a relay. Physical phone audio routing, cellular connections and lock-screen alerts still need device checks.

စမ်းသပ်စက်နဲ့ ဝဘ်ကြား အသံ၊ ဗီဒီယို အပြန်အလှန် စစ်ထားပါတယ်။ ဖုန်းအစစ်ပေါ်က အော်ဒီယို၊ မိုဘိုင်းဒေတာနဲ့ မျက်နှာပြင်ပိတ်ထားချိန် အကြောင်းကြားချက်တွေက စက်အလိုက် စစ်ဖို့ ကျန်ပါတယ်။

### ဖိုင်စစ်ဆေးရန် · Verify the download

ဖိုင်ရဲ့ SHA-256 နဲ့ လက်မှတ်ရဲ့ SHA-256 က သီးခြားတန်ဖိုးတွေပါ။ သက်ဆိုင်တဲ့ တန်ဖိုးနဲ့ တိုက်စစ်ပါ။ မတူရင် မထည့်သွင်းဘဲ [သီးသန့်ဆက်သွယ်ပါ](../SECURITY.md)။

**APK SHA-256** · identifies the exact 7.2 file

```text
7179afba91a2f220b7f06da7af4d5db9af081710432c2789ad3d0e5a9b6ae387
```

**Signing certificate SHA-256** · identifies the signing certificate used by the mobile releases from 2.1 through 7.2

```text
3f0f4c1a089510b70f7d06feeb3637ebc0ff3e3c13f6d1c2e98c0e4bd3f18208
```

On Linux, save the APK and its `.sha256` file in the same folder. Run the following command in that folder. Look for **OK**.

```sh
sha256sum -c SHINGRA-Android-7.2.apk.sha256
```

With [Android SDK Build Tools](https://developer.android.com/tools/apksigner), check the signature and compare the signer certificate SHA-256 digest above with a trusted copy of the fingerprint.

```sh
apksigner verify --verbose --print-certs SHINGRA-Android-7.2.apk
```

A file checksum can detect a changed download. Installation approval is separate. If your phone asks for developer verification, see [device authorization](../SUPPORT.md#installation).

## ဗားရှင်းဟောင်းများ · Archive

အသစ်ထည့်သွင်းဖို့ အပေါ်က 7.2 ကို ရွေးပါ။ အောက်ပါလင့်ခ်တွေက ယခင်ထုတ်ဝေခဲ့တဲ့ ဗားရှင်းတွေပါ။

For new installations and calls, use **7.2** above. The older GitHub Releases entries cover legacy versions.

| Version | Availability | What to expect |
| --- | --- | --- |
| **Mobile 7.1** | [7.1 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-7.1.apk) · [Checksum](../downloads/SHINGRA-Android-7.1.apk.sha256) | Update to 7.2 before placing or answering calls. |
| **Mobile 7.0** | [7.0 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-7.0.apk) · [Checksum](../downloads/SHINGRA-Android-7.0.apk.sha256) | Native Android with optional private text and manual settings sync. |
| **Mobile 6.1.1** | [6.1.1 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-6.1.1.apk) · [Checksum](../downloads/SHINGRA-Android-6.1.1.apk.sha256) | Use the current release for new account registration. |
| **Mobile 6.1** | [6.1 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-6.1.apk) · [Checksum](../downloads/SHINGRA-Android-6.1.apk.sha256) | Sign-in methods, push status and Page management. |
| **Mobile 6.0** | [6.0 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-6.0.apk) · [Checksum](../downloads/SHINGRA-Android-6.0.apk.sha256) | Native Android client with adaptive phone and tablet layouts. |
| **Mobile 5.0** | [5.0 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-5.0.apk) · [Checksum](../downloads/SHINGRA-Android-5.0.apk.sha256) | Native live streams, video editing and group calls. |
| **Mobile 4.0** | [4.0 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-4.0.apk) · [Checksum](../downloads/SHINGRA-Android-4.0.apk.sha256) | Native direct calls and media tools. |
| **Mobile 3.0.1** | [3.0.1 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-3.0.1.apk) · [Checksum](../downloads/SHINGRA-Android-3.0.1.apk.sha256) | Previous client with embedded browser features. |
| **Mobile 3.0** | [3.0 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-3.0.apk) · [Checksum](../downloads/SHINGRA-Android-3.0.apk.sha256) | Feed, Reels, chat, profiles and publishing. |
| **Mobile 2.2** | [2.2 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-2.2.apk) · [Checksum](../downloads/SHINGRA-Android-2.2.apk.sha256) | WebView client with native text mode. Use the 7.2 update. |
| **Mobile 2.1** | [2.1 APK](https://github.com/njangzaumun/SHINGRA-Android/raw/refs/heads/main/downloads/SHINGRA-Android-2.1.apk) · [Checksum](../downloads/SHINGRA-Android-2.1.apk.sha256) | Same application ID and certificate as 2.2. |
| **Native 2.0** | [2.0 APK](https://github.com/njangzaumun/SHINGRA-Android/releases/download/v2.0/SHINGRA-Native-2.0.apk) · [Details](https://github.com/njangzaumun/SHINGRA-Android/releases/tag/v2.0) | Android 8+ native Feed, Reels, Chats, Activity and Profile. Sign in again after upgrading. |
| **1.1** | [Pre-release details](https://github.com/njangzaumun/SHINGRA-Android/releases/tag/v1.1) · [1.1 APK](https://github.com/njangzaumun/SHINGRA-Android/releases/download/v1.1/SHINGRA-Android.apk) | Android 8+ web client. The 74,643-byte download uses Android System WebView to load the site. |

- Android package for 1.1 and 2.0 — `com.dailyfreevpn.shingra`
- **2.0 APK SHA-256** — `c17421ca107b8799961d7b9fd56d7d882c846710a10c0eb21d5d433baaaabaad`
- **1.1 APK SHA-256** — `a1e3c20c10f60d1cf1757d58fec01588cf68dfb6d2dada4552544fed571731d1`
- **1.1 and 2.0 signing certificate SHA-256** — `83483524273907b1e2fc9bb3c16f97cf5cf185abc4fb8028152bdecaacaf8d5f`
