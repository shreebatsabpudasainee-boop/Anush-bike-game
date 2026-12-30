# Apex Rider — Turbo Highway (iOS / iPhone Bike Racing Game)

An iPhone-ready arcade superbike racing game featuring the rider from your uploaded photo, complete with custom title artwork, iOS home screen icons, real-photo rider face badge & live rider cam, 3 scenic tracks, 3 superbikes, synthesized Web Audio engine sound, and offline PWA support.

## Features
- **Custom Rider Integration**: Uses your exact photo portrait in the live corner **Rider Cam**, title badge, results podium, and selectable **Photo Face** mode on the bike (or toggle to **Helmet** mode). Matches the charcoal suede jacket and khaki pants on the rider model!
- **3 Scenic Tracks**:
  - **Sunlit Valley** (lush green hills + terracotta garden pillars)
  - **Coastal Sunset** (ocean horizon, palm trees, golden sky)
  - **Alpine Night** (twilight stars, glowing streetlamps, snow-capped silhouette)
- **3 Selectable Superbikes**: `Crimson RR`, `Stealth GP`, and `Solar Volt` with distinct top speed, handling, and nitro curves.
- **2 Modes**: **Grand Prix** (2 laps vs. 7 AI rival bikes) and **Endless Highway** (3-shield survival + near-miss combos).
- **iPhone-First Controls**:
  - **Touch Pads** (default, ergonomic thumb buttons with Auto-Gas ON)
  - **Swipe / Drag** (analog horizontal steering anywhere on screen)
  - **Tilt / Gyro** (uses `DeviceOrientationEvent.requestPermission()` for iOS 13+ Safari)
  - **Keyboard** fallback (`←`/`→` or `A`/`D`, `↑`/`W`, `↓`/`S`, `Space`/`Shift` for Nitro, `P` to pause)
- **iOS Polish**: `viewport-fit=cover`, safe-area insets for Notch / Dynamic Island, `100dvh`, `touch-action: none`, Web Audio engine synth unlocked on first tap, and offline caching via service worker.

## Play Now in Safari (Live URL)
**[https://shreebatsabpudasainee-boop.github.io/Anush-bike-game/](https://shreebatsabpudasainee-boop.github.io/Anush-bike-game/)**

## How to Play on Your iPhone

### Option 1: Install to iPhone Home Screen (Fastest — No Mac Needed)
1. Open the live URL above in **Safari** on your iPhone (HTTPS is enabled via GitHub Pages for **Service Worker offline play** and **iOS Tilt/Gyro permissions**).
2. Tap the **Share** icon → **Add to Home Screen**.
3. Launch **Apex Rider** directly from your Home Screen icon in full-screen app mode!

### Option 2: Test Locally on Wi-Fi
```bash
python3 -m http.server 8080
```
Open `http://<your-computer-ip>:8080` on Safari on the same Wi-Fi network.

### Option 3: Wrap as a Native iOS App (Xcode / Capacitor)
If you want an `.ipa` or App Store build on a Mac with Xcode:
```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/ios
npx cap init "Apex Rider" "com.example.apexrider" --web-dir .
npx cap add ios
npx cap open ios
```
Then set your Apple Developer Team in Xcode and run directly on your iPhone.
