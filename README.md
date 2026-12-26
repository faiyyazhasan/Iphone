# MedicineCare iOS WebView App (`https://www.medicinecare.in/`)

This folder contains a complete SwiftUI + `WKWebView` iOS app project for **MedicineCare**.

## Included Features
- **Live Website**: Loads `https://www.medicinecare.in/` inside a full-screen `WKWebView`
- **Pull-to-Refresh** & **Top Loading Progress Bar**
- **Offline Screen** with one-tap **Retry**
- **Native Deep Links**: Opens `tel:`, `mailto:`, `whatsapp:`, and external links in native iOS apps while keeping `medicinecare.in` and `razorpay.com` inside the app
- **Prescription Upload & GPS Permissions**: Preconfigured `Info.plist` keys for Camera, Photo Library, and Location
- **Swipe Back/Forward** navigation gestures
- **App Icon**: `M+` MedicineCare icon ready in `MedicineCare/Assets.xcassets/AppIcon.appiconset`

## How to Build & Run on iPhone (Requires macOS + Xcode)
> **Note**: Windows cannot compile or sign iOS `.ipa` binaries; Apple requires Xcode on macOS.

1. Copy this `MedicineCare-iOS-WebView` folder to a Mac (or open via GitHub / MacinCloud).
2. Install XcodeGen (`brew install xcodegen`) and run:
   ```bash
   xcodegen generate
   open MedicineCare.xcodeproj
   ```
   *(Or create a new Xcode iOS App project named `MedicineCare` and replace `MedicineCareApp.swift`, `ContentView.swift`, `Info.plist`, and `Assets.xcassets` with the files in this folder.)*
3. In Xcode -> **Signing & Capabilities**, select your **Apple Developer Team**.
4. Connect your iPhone (or choose an iPhone Simulator) and press **Run (`Cmd + R`)**, or use **Product -> Archive** to publish to **TestFlight / App Store**.
