# Study Tracker — Android build project

This project packages the supplied enhanced Study Tracker HTML in a native Android shell using Capacitor 6 and the Capacitor Local Notifications plugin 6.

## Notification behaviour

- Uses Android's native notification scheduler (not browser-only notifications).
- The HTML already builds schedules for dated tasks, daily tasks, timetable blocks, appointments, revision reminders and focus/break timer completion.
- Scheduled notifications are handed to Android so they can be delivered while the app is backgrounded or closed.
- The app requests Android notification permission when Notifications is enabled.
- Exact alarm access may need to be enabled manually on Android versions that restrict exact alarms.
- Android battery optimisation / vendor background restrictions can still affect delivery on some devices. Test on the target phone.

## Build the APK

Requirements: Android Studio with Android SDK installed, JDK 17, Node.js 18+.

1. Extract this folder on a computer.
2. Open a terminal in this folder and run:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio, allow Gradle sync and install the required Android SDK components.
4. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. The debug APK is normally at `android/app/build/outputs/apk/debug/app-debug.apk`.

For a distributable APK, use **Build → Generate Signed Bundle / APK → APK**, create and safely store a signing key, and build a release APK.

## Android notification permissions

The Local Notifications plugin handles Android's notification runtime permission. Android 12+ may also restrict exact alarms. The app checks whether exact-alarm access is available and falls back to inexact delivery if it is not. For the most reliable scheduled times, open Android Settings → Apps → Special app access → Alarms & reminders → Study Tracker and allow it (menu names vary by Android version).

On Xiaomi/Redmi phones, also open Settings → Apps → Manage apps → Study Tracker → Battery saver and select **No restrictions**; enable **Autostart** if that option exists. These vendor settings are outside the app's control and can otherwise delay background alarms.

## First launch notification test

1. Install the APK.
2. Open Study Tracker → Settings → Notifications and switch it on.
3. Accept Android's notification permission prompt.
4. If Android offers **Alarms & reminders** / exact alarm access, enable it for Study Tracker for more precise scheduled delivery.
5. Tap **Send a test notification**. It should arrive in about 15 seconds; lock the phone or close the app after tapping.
6. Also create a test task for a few minutes ahead and confirm it arrives.

## Important notes

- This environment does not include the Android SDK or Gradle, so it cannot compile and sign an APK here. This folder is the Android-ready source project; Android Studio performs the final APK build.
- App data is stored locally in the WebView. Export backups before uninstalling or clearing app storage.
- Keep the `appId` in `capacitor.config.json` stable after publishing, or Android will treat it as a different app.
