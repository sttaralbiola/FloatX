# FloatSpace

FloatSpace is an Android floating-app workspace built around Shizuku.

## Features
- Select installed launcher apps and games from the main app.
- Open selected apps in resizable floating windows.
- Drag the dock bubble to either screen edge and tap it to open the app launcher.
- Minimize a floating app to its own movable app-icon bubble. The virtual display remains allocated while the foreground service is running.
- Optional boot start, battery-exemption prompt, app-size presets and game landscape mode.
- Android debug APK built by GitHub Actions.

## Build
Open Actions → Build FloatSpace APK and run the workflow, or push to main.
The artifact is named FloatSpace-APK.

## Setup
1. Install FloatSpace and Shizuku.
2. Start Shizuku using Wireless debugging / pairing on supported Android versions.
3. Allow FloatSpace to use Shizuku.
4. Grant Display over other apps and notification permission when requested.
5. Select apps, start the dock, then tap the floating bubble.

## Compatibility notes
- The floating launcher uses Android virtual-display APIs and Shizuku shell permissions to host real app activities.
- Support depends on Android version and device firmware. Android 12 devices use the standard virtual-display fallback; some apps may refuse to run on secondary displays.
- A foreground notification and optional partial wake lock keep the dock service active. Android power management, vendor battery controls and screen-lock policy can still stop or restrict background work.
- The app does not guarantee that every app remains interactive with the display off or phone locked.
- DRM, banking, security-sensitive, camera or protected-content apps may block this mode.

## Permissions
The app requests overlay, foreground-service, notification, wake-lock, boot-receiver, package-visibility and Shizuku permissions.