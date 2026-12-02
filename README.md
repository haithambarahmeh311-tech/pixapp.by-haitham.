# PixelBeat — Android 6+ Landscape Spider-Verse Media Remote

A lightweight, completely offline native Android (Kotlin) app built for an old Android 6.0+ (`minSdk 23`, including **Huawei Y3 2017**) placed horizontally on a desk as a fullscreen dark-mode pixel-art LED display and remote controller for **Anghami** (`com.anghami`) or any active media player.

## Features
- **Minimum SDK 23 (Android 6.0 Marshmallow)**, targeting SDK 34, tested layout sizing for `854×480` landscape screens.
- **Landscape + Fullscreen Dark Theme + Keep Screen On**: Uses `sensorLandscape`, `FLAG_KEEP_SCREEN_ON`, `android:keepScreenOn="true"`, and sticky immersive bars so the phone never sleeps while the app is open.
- **24×24 Fine Rounded LED Pixel-Art Matrix**: Custom `LedMatrixView` cycling every 3 seconds through **Spider-Man**, **Gwen Stacy**, and **Miles Morales**—each with a slow, lifelike eye-blinking animation.
- **Top-Right Pixel Clock & Battery HUD**: Custom `PixelStatusHudView` rendering the current time and device battery icon + percentage in matching LED pixels (`BatteryManager` + `ACTION_TIME_TICK`).
- **MediaSessionManager + MediaController**:
  - Implements `MediaNotificationListenerService` (`NotificationListenerService`).
  - Prompts for Notification Access (`Settings.ACTION_NOTIFICATION_LISTENER_SETTINGS`) on first launch if not granted.
  - Prefers `com.anghami` when active; falls back to the first active media session.
  - Registers `MediaController.Callback` to live-update song title, artist name, and Play/Pause state.
- **100% Offline**: No `INTERNET` permission, no accounts, no external APIs.

## Huawei Y3 (2017) & Android 6 Setup
1. Open `android-app` in **Android Studio** and build/run on your phone (`minSdk 23`).
2. Tap **Enable Notification Access** on first launch and enable **PixelBeat Media Display**.
3. On Huawei EMUI 4.1, keep **Anghami** enabled in **Settings → Protected apps** so EMUI doesn't pause Anghami in the background.
