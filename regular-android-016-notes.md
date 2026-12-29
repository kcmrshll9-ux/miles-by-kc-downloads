# Regular Android 0.1.6

Download **Miles-by-KC-0.1.6-Android.apk** on Android 8.0 or newer. This is the signed regular release from December 9, mirrored unchanged to this public downloads repository. Use it for daily mileage; the experimental Uber Auto Shift preview is a separate debug Test build.

- GPS recording resumes when a reliable signal returns. Recovered intervals stay in trip history.
- Open **Trips → GPS signal map** to see the last reliable point before a gap and the first reliable point after it, with measured times and accuracy. The optional street map uses OpenStreetMap. Unmeasured distance is not guessed.
- Interrupted recording or revoked location permission can still need attention.

The regular app and the Test app have separate local trip databases. Before removing any old Test app, end the active shift and export a full JSON backup via **Reports → Export full backup**. Restore it if desired using **Reports → Import a backup** and verify the records.

The APK and original SHA-256 checksum are unchanged. Android signing certificate SHA-256: `9c13e6804ab617f617e1f21750e385bd85d9cf17a8a5c35c29da8e8c4d4dae3a`.

[Experimental Auto Shift Test 2](https://github.com/kcmrshll9-ux/miles-by-kc-downloads/releases/tag/v0.1.6-auto-shift-test.2) is for parked testing; actual automatic start and stop remain unverified. This is an Android installer, not an iPhone installer. Miles by KC is independent and not affiliated with Uber or the IRS.
