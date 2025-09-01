# image_cropper_demo

Demo Flutter project showing how to use `image_cropper` (v9.1.0) with Android.

This README focuses on the platform setup steps and troubleshooting required to make the plugin (and its native dependency uCrop) work correctly.

## Quick checklist

- pubspec: add `image_cropper: ^9.1.0` and `image_picker` (and any UI packages you use)
- Android embedding: use Flutter Android v2 embedding (FlutterActivity / Kotlin) in `MainActivity`
- AndroidManifest: declare `com.yalantis.ucrop.UCropActivity` and correct metadata inside the `<application>` block
- Gradle repos: ensure JitPack/maven repositories are available so the uCrop artifact can be resolved
- Gradle deps: if resolution problems appear, add `implementation 'com.github.yalantis:ucrop:2.2.10'` to app Gradle to force packaging
- Resources/styles: add a small `Ucrop.CropTheme` and a color resource if you reference it
- Reinstall: uninstall any older app from device before installing newly built APK

## Dependencies (pubspec)

Add the plugin versions to `pubspec.yaml`

```yaml
dependencies:
  flutter:
      sdk: flutter
  image_cropper: ^9.1.0
  image_picker: ^0.8.0
  # optional UI helper used in demo
  dotted_border: ^2.0.0
```

Run:

```bash
flutter pub get
```

## Android-specific setup (required)

This plugin depends on the native uCrop library. On Android you must ensure the AAR/JAR is resolved and that the UCrop activity is visible in the final merged manifest.

### Android embedding

- Use Android v2 embedding. MainActivity should extend `io.flutter.embedding.android.FlutterActivity` (Kotlin recommended). Example location:
`android/app/src/main/kotlin/com/example/image_cropper_demo/MainActivity.kt`

### Declare the UCrop activity in your app manifest

- Add the UCrop activity inside the `<application>` element in `android/app/src/main/AndroidManifest.xml`:

```xml
<activity
    android:name="com.yalantis.ucrop.UCropActivity"
    android:exported="false"
    android:theme="@style/Ucrop.CropTheme"
    android:hardwareAccelerated="true" />
```

### Ensure Gradle resolves uCrop (JitPack)

- uCrop is published via JitPack/npm in some versions. Add JitPack to your top-level Gradle repositories if needed (project `build.gradle` / `settings.gradle`):

```gradle
// android/build.gradle (or settings.gradle pluginManagement repositories)
repositories {
    google()
    mavenCentral()
    maven { url 'https://www.jitpack.io' }
}
```

- If the plugin's transitive dependency is not being packaged, add an explicit implementation in the app module (`android/app/build.gradle` or `build.gradle.kts`):

```gradle
dependencies {
    implementation 'com.github.yalantis:ucrop:2.2.10'
}
```

1) Add UCrop theme and any missing resources

- Add a small theme and a color resource referenced by the manifest so resource linking succeeds:

`android/app/src/main/res/values/styles.xml` (add inside `<resources>`):

```xml
<style name="Ucrop.CropTheme" parent="Theme.AppCompat.Light.NoActionBar">
    <item name="android:windowBackground">?android:colorBackground</item>
    <item name="android:colorPrimary">@color/ucrop_color</item>
    <item name="android:colorAccent">@color/ucrop_color</item>
    <item name="android:windowNoTitle">true</item>
</style>
```

`android/app/src/main/res/values/colors.xml`:

```xml
<resources>
    <color name="ucrop_color">#FF4081</color>
</resources>
```

### Build and verify

- Clean and build so Gradle resolves deps and the AAR is merged:

```bash
flutter clean
flutter pub get
flutter build apk --debug
```

- Inspect the APK's manifest to confirm `UCropActivity` is present (example using `aapt`):

```bash
/path/to/android/sdk/build-tools/<version>/aapt dump xmltree build/app/outputs/flutter-apk/app-debug.apk AndroidManifest.xml | grep -n UCropActivity -n || true
```

If the activity shows in that output, the APK contains the activity and the plugin should be able to start it at runtime.

### Reinstall on device (important)

- Uninstall any previously installed package with the same application id before installing the new build. Otherwise an older installed APK that lacks the activity may remain on the device and cause ActivityNotFound:

```bash
adb uninstall com.example.image_cropper_demo
adb install -r build/app/outputs/flutter-apk/app-debug.apk
```

## Common runtime failure: ActivityNotFoundException

- Symptom: PlatformException: ActivityNotFoundException when the plugin tries to start `com.yalantis.ucrop.UCropActivity`.
- Causes & fixes:
  - Old APK installed on device (uninstall + reinstall will fix).
  - uCrop AAR not resolved/packaged (add JitPack and/or explicit implementation to app Gradle).
  - Manifest merging excluded the activity (verify merged manifest with `aapt` or inspect `build/intermediates/merged_manifests/<variant>/AndroidManifest.xml`).

## Debugging tips

- Check Gradle cache to confirm uCrop artifact resolution: `~/.gradle/caches/...` and look for `jetified-ucrop-2.2.10.aar` or `classes.jar`.
- Use `aapt` or `apkanalyzer` to inspect APK manifest (examples above).
- If you see the activity in the APK but the device still throws ActivityNotFound, definitely uninstall the old app on the device and reinstall.
- Capture logcat when reproducing the error to get the exact intent and stack trace:

```bash
adb logcat -v time | sed -n '1,200p'
# reproduce the issue, then stop capture and inspect the ActivityNotFoundException stack
```

## iOS & Web notes

- Note about temporary files: the cropped result file is written to the platform temporary area by default — on iOS it is saved in `NSTemporaryDirectory`, and on Android it is saved in the application's cache directory. Those files can be removed by the OS at any time. If you need the cropped image permanently, move or copy it to your app's persistent storage (for example Documents or external storage) after cropping.

- iOS:
  - The plugin uses native `TOCropViewController`-based UI on iOS. Run `pod install` inside the `ios/` folder and open the generated workspace in Xcode when you make native changes.
  - Customization helper: `IOUiSettings` wraps the iOS-specific UI properties you can set (minimumAspectRatio, initial rect, toolbar button visibility, titles, cropStyle, aspectRatioPresets, etc.). Use these to configure the TOCropViewController behaviour and appearance.

- Web (important differences):
  - The Web implementation uses `cropperjs` and its configuration surface is different from native. Some mobile-only options (for example `compressQuality`) may not apply on Web.
  - `WebUiSettings` is required for Web and exposes many cropperjs options (size, viewMode, dragMode, initialAspectRatio, modal/guides/center/highlight/background, movable/rotatable/scalable/zoomable, cropBox movable/resizable, min container/crop sizes, zoom options, and theme/translations/custom builders).
  - If you provide custom dialog or route builders (`customDialogBuilder` / `customRouteBuilder`), those builders must wire the cropper lifecycle correctly: call `initCropper()` during initState and call the provided `crop()` function to obtain the result and return it via `Navigator.of(context).pop(result)` so the plugin receives the cropped data.

Below is a short checklist for platform specifics:

- iOS: run `pod install` in `ios/` and verify `Info.plist` / entitlements as needed.
- Web: provide `WebUiSettings(context: context)` and, when using custom builders, ensure `initCropper()` and `crop()` are called from your dialog/route code.

## Minimal verification steps (summary)

1. Add plugin to `pubspec.yaml` and `flutter pub get`.
2. Ensure Android v2 embedding and `MainActivity` is correct.
3. Add UCrop activity to `AndroidManifest.xml` inside `<application>`.
4. Add JitPack to Gradle repos and/or explicit `implementation 'com.github.yalantis:ucrop:2.2.10'` to app Gradle if resolution fails.
5. Add UCrop theme/resource if referenced.
6. `flutter clean` → `flutter build apk` → `adb uninstall` → `adb install`.

## References

- [image_cropper plugin](https://pub.dev/packages/image_cropper)
- [uCrop (Android)](https://github.com/Yalantis/uCrop)
