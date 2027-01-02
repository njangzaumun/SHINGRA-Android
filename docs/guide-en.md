[Home](../README.md) · [မြန်မာ](guide-my.md) · [Troubleshooting](../SUPPORT.md)

# Using SHINGRA 7.7.0 on Android

[Download the APK](https://github.com/njangzaumun/SHINGRA/raw/refs/heads/main/downloads/SHINGRA-Android-7.7.0.apk) · [Open the web app](https://sr.dailyfreevpn.com/) · [View screenshots](screenshots.md)

## Install or update

1. On an Android 8.0 or newer phone or tablet, download **SHINGRA-Android-7.7.0.apk**. Open the file from Downloads. [Check the file and signature](releases.md) if you are unsure about its origin.
2. For a first installation, choose **Install → Open**. For original builds 2.1 through 7.6.6, choose **Update**. Keep the installed app and your local drafts. Versions 1.1 and 2.0 used a different package, so sign in again in the new app.

   **On first launch**, choose **Allow** if Android asks for notification permission. On Android 13+ the app asks once automatically. Android 8–12 have no runtime notification prompt. With permission and a signed-in account, SHINGRA connects background calls and messages automatically. Existing grants are reused.

3. If the installer reports **App not verified**, follow [device authorization help](../SUPPORT.md#installation). The [web app](https://sr.dailyfreevpn.com/) is available while you wait.
4. After installing 7.7.0, the app checks for updates when opened. You can also tap the download icon on the sign-in screen or **Settings → Check for updates**. Choose **Later** to keep using the app or **Update** to download. If Android asks, allow installation from SHINGRA, return to the app and confirm **Update**.

**New in 7.7.0**

Choose one of four accent colors in Settings. Tap **Read more** to expand a long post in the feed. Double-tap or pinch a photo to zoom. The phone sign-in field also accepts Burmese digits.

## Comment on a post

Feed opens with **All**, **Friends** and **For you**. Where comments are allowed, tap the field beside your photo under a post. Type a comment or choose an emoji, then tap the send arrow. Open the comments and tap **Reply** to respond to someone. Check the name above the field or tap × to cancel the reply.

## Sign in or link an account

Already use SHINGRA on the web? Sign in to that account first. Open **Settings → Your account → Sign-in methods** to link an eligible provider to the same profile.

| Method | Steps |
| --- | --- |
| New account | Tap **Create account**. Enter your name, username, email, password and date of birth (YYYY-MM-DD). Review the terms. If you agree, choose **Send code** and enter the six digits from the email in SHINGRA. |
| Returning user | Enter your email and password. Use **Forgot password** for an email reset. |
| Google | Tap **Continue with Google**, select your account in the system browser and follow the prompt back to SHINGRA. |
| Phone | Select the country code, enter a number already linked to your account, tap **Continue** and use your password. SMS codes are unavailable. |
| Facebook | Available to eligible test accounts only. Use another linked method if you are outside the test group. |

## Make or receive a call

1. Open a one-to-one conversation in **Chat**. Tap the phone for a voice call or the camera for a video call. On smaller screens, tap the phone and choose a call type.
2. Grant microphone access for the call and camera access for video. **While using the app** lets Android remember the choice where supported. A one-time grant can expire. [Android permission controls](https://support.google.com/android/answer/9431959?hl=en)
3. To try a web call, use a second account on another device. Keep the SHINGRA tab open and allow the browser to use the microphone and, for video, the camera. Try both directions.
4. The open app displays the caller on a full screen. Tap **Answer** to join or **Decline** to dismiss. When the app is in the background, Android 12+ can show both actions in the call notification.
5. Use **Mute** to stop sending audio, **Speaker** to change the output and **Flip** to switch cameras. On supported devices, **PiP** moves the call into a small window. Your microphone and camera can remain live. Tap **End** to finish.

Choosing **Stop** or **Don’t allow** keeps alerts off. Microphone and camera access are requested separately when needed. If full-screen calls are unavailable, answer from the call notification. [Troubleshoot calls](../SUPPORT.md#calls)

To check a missing alert, open **Settings → Conversations and focus → Push status**. Registration confirms that the service accepted the device. Delivery also depends on the network and device settings.

**Group calls** — Open a group and use the group icon to start or join. To create a group, choose **Chat → ⋯ → New group chat** and select 2–15 other people. Group calls connect participants directly to one another. Each additional connection can increase upload use.

## Chat, publish and discover

| Feature | What you can do |
| --- | --- |
| Chat | Keep up to three conversations at the top with **Pin chat**. Most recent conversations appear first within each section. Choose **All**, **Unread** or **Groups**. Tap **⋯** at the top right for **New message** or **New group chat**. The same Chat menu contains archived chats, starred messages, transfers and call history. Your drafts, pins and muted chats are preserved. Tap a message to reply, forward or react. |
| Voice and scheduled messages | Record up to three minutes of audio. Schedule text up to six days ahead. Stay signed in. Android can delay delivery until it has a network connection and can run the job. |
| Feed and Profile | Choose **Saved** or **Liked** with the filter icon in Feed. Open **Profile → Tools → My content** for Lists, Reposts, Playlists or Story Archive. Pull down at the top to refresh. Open **Profile → Posts** for posts including text, pin a post, edit your cover or share a profile QR code. |
| Create | Tap **+** at the top of Feed to open the post editor. Check the text count and audience, then tap **Publish** when ready. Capture or choose media, crop, rotate, adjust color or add a caption. Trim, mute or change video speed from 0.5× to 2×. Review the audience before publishing. Try a poll, a thread, a 24-hour note or a scheduled text post. |
| Reels and Live | Organize Reels in playlists. Watch via **Feed → Live** or broadcast from **Profile → Tools → Create → Live**. Viewers can watch without transmitting audio or video. Smaller audiences need less upload bandwidth from the host. |
| Pages | Open **Profile → Tools → Page tools → My Pages** for roles, activity, draft text, scheduling, Page posts and text replies. Manage invitations, followers and blocking in Connections. Some administration tools require the web app. |
| Settings | Open **Your account** for sign-in and account options. Each category opens separately. Back returns to your previous menu. Search for an option or long-press it to pin up to four shortcuts. Choose **Language** to change the interface. The 106 language choices include machine-assisted translations. Some labels fall back to English. Posts and messages keep their original language. |

## Permissions and privacy

- **Network and alerts.** The app uses your connection for messages, uploads and calls. An optional visible background service helps keep alerts connected and can use data and battery. Android may restrict background work. Installation is free. Check network charges and any optional paid request before proceeding.
- **Media.** The camera and microphone are used for capture and calls. Audio settings let you switch output. For still-photo face effects, detected regions are processed on the device and discarded when you leave the editor. Review the exported image before sharing.
- **Location.** Confirm before sharing a fixed approximate map link. This feature does not track your movements in the background. Opening a map link uses a separate map service.
- **Device locks.** App and chat locks use device authentication to protect local access. Set up protection separately on each device.
- **Optional encrypted text.** In a one-to-one chat, choose **Generate a shared key** and exchange the key in person or through a trusted separate channel. Keep the key out of the chat. Select **Encrypted text** on each message you want to protect. Anyone with that key can read and create messages. There is no key recovery, identity verification through the key or forward secrecy. The service can see participants, timing and delivery information. Ordinary messages, calls, locations and files are outside this feature.
- **Account controls.** Open **Settings → Safety and identity → Account controls** for data export, deactivation and deletion. Read the confirmation before proceeding.

## Offline use, sync and files

**Sync pinned settings** copies matching shortcuts on request. Platform-specific shortcuts stay on their device. Confirm each transfer of draft text to or from your account. Other signed-in devices can read synced text. Attachments and audience choices stay local.

Recent feed text, conversations and drafts can occupy up to 48 encrypted cache entries for up to seven days. Uploads and downloads need connectivity. Open **Chat → ⋯ → Transfers** to check progress, including on Android 8 and 9. Android 10+ also saves downloaded files under **Downloads → SHINGRA**.

Sign-out clears the temporary cache and cancels queued transfers. Downloads and imports can remain on the device. Long-press a saved item in the offline library to review deletion. Local imports support photos and MP4 videos up to 128 MiB. Animated GIF attachments are limited to 4 MiB, 1,280 pixels per side and 1,048,576 pixels in total.

[Terms and privacy](https://sr.dailyfreevpn.com/policies?lang=en) · [Rights and reporting](https://sr.dailyfreevpn.com/rights) · [Security](../SECURITY.md) · [Email support](mailto:support@dailyfreevpn.com)
