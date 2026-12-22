# Arena Dock

Independent, Game Turbo-inspired game toolkit for Android 10+ (target: Redmi 9A). Kotlin, no root.
Not affiliated with Xiaomi. See Settings > "What is real, what is not" inside the app.

## Build
1. Android Studio Hedgehog (2023.1) or newer, JDK 17.
2. File > Open > this folder. Let Gradle sync (it downloads Gradle 8.2, AGP 8.2.2, Kotlin 1.9.22).
   If there is no gradlew, run `gradle wrapper --gradle-version 8.2` once, or let Android Studio handle it.
3. Run the `app` configuration on the phone (USB debugging) or build APK > Build APK(s).

## First-run permissions (Settings screen lists each with a Grant button)
- Display over other apps  -> sidebar and HUD
- Modify system settings   -> brightness
- Do Not Disturb access    -> DND
- Accessibility service    -> screenshot button only
Screen recording shows the system consent dialog every time.

## MIUI note
MIUI may also gate overlays behind "Display pop-up windows while running in the background"
(App info > Other permissions) and may kill background services unless Autostart/Battery saver is set to
"No restrictions". These are Xiaomi settings that an app cannot change.
