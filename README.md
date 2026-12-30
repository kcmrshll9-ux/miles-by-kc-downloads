# Miles by KC

Record business mileage and trips on Android 8.0 or newer. Download the installers directly below; no GitHub account is needed.

## Download for Android

| Version | Download | Details |
| --- | --- | --- |
| **Regular Android 0.1.6 — daily mileage** | **[Download regular APK](https://github.com/kcmrshll9-ux/miles-by-kc-downloads/releases/download/v0.1.6/Miles-by-KC-0.1.6-Android.apk)** | [Release notes and checksum](https://github.com/kcmrshll9-ux/miles-by-kc-downloads/releases/tag/v0.1.6) |
| **Experimental Uber Auto Shift — Test 3** | **[Download Test 3 APK](https://github.com/kcmrshll9-ux/miles-by-kc-downloads/releases/download/v0.1.7-auto-shift-test.3/Miles-by-KC-0.1.7-Auto-Shift-Test-3.apk)** | [Release notes and checksum](https://github.com/kcmrshll9-ux/miles-by-kc-downloads/releases/tag/v0.1.7-auto-shift-test.3) |

Use the regular app for daily mileage. Test 3 is a debug-signed preview for parked testing; automatic first start has worked on a physical phone; repeat shifts and automatic stop still require physical-device verification. The regular 0.1.6 installer is mirrored unchanged from the original signed release.

[Browse all Android versions, including older GPS test builds](https://github.com/kcmrshll9-ux/miles-by-kc-downloads/releases).

## Installing and preserving trips

1. Open the desired download link on your Android phone and install the APK.
2. The regular and Test apps have different app identities and separate local trip databases. Test 3 can replace an older Test build only if Android accepts its signature.
3. If Android reports a signing conflict, **do not uninstall any app before saving its records**. End any active shift and use **Reports → Export full backup** to save the JSON outside the app. If replacement is needed, remove only the older Test app, install the new Test APK, then use **Reports → Import a backup** and verify trips.
4. Test Uber Auto Shift while parked: in the Test app, go to **Track → Uber Auto Shift**, allow notification access, arm it once, go online, go offline, then go online again. Confirm the arm stays enabled and two separate trips are saved. Manual End retains arm; explicitly Disarm before manual Start.

These are Android APKs, not iPhone installers. Google Play and signed iPhone distribution are separate work.

## Buy Me a Coffee

Open **Settings** and tap the gold **Buy Me a Coffee** button, or visit [KC's support page](https://buymeacoffee.com/run4ourfun). Contributions are optional; mileage features remain available without payment.

## Privacy and ownership

The app stores mileage records on the device. This public page hosts versioned Android downloads; the application source is maintained separately. Original application copyright © 2026 KC. Third-party components retain their own licenses, available in the app's Settings. Miles by KC is independent and not affiliated with Uber or the IRS.
