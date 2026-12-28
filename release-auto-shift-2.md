# Uber Auto Shift • Android preview 2

The first phone test revealed that Uber's actual notification says **“You are currently online.”** This update recognizes the exact wording and contracted variant. It also displays a diagnostic if the recognized notification is not ongoing; the feature does not start automatically from a transient alert.

Experimental opt-in feature for Android 8 or newer. Install **Miles-by-KC-0.1.6-Auto-Shift-Test-2.apk** separately from the stable app. It is debug-signed and uses a separate Android application identity/database. Finish any running shift and save a full JSON backup first. If Android reports a signing conflict with an older Test app, do not uninstall it without backing up its records.

## What changed
- Under Track → Uber Auto Shift, explicitly allow Android Notification Access and arm the feature once while Miles is visible.
- When the official Uber Driver ongoing online notification matches the supported status text, the armed service starts GPS capture. When the observed notification is canceled by the Uber app, a quiet-window check attempts to end the shift, saves it for review, and returns to armed idle. GPS is not subscribed while waiting.
- No Uber credentials, microphone, accessibility service or background-location permission. Android's Notification Access grant is broad; Miles filters locally and does not store notification content. Manual controls remain available. Re-arm after reboot/force-stop, and check recording before driving.

## Verification and limitations
Source: [draft PR #22](https://github.com/kcmrshll9-ux/Miles-by-KC/pull/22), exact commit [4d74349d61947239fd7b625274707f22cca308df](https://github.com/kcmrshll9-ux/Miles-by-KC/commit/4d74349d61947239fd7b625274707f22cca308df).

[Android packaging, emulator recording/recovery, and native automated tests](https://github.com/kcmrshll9-ux/Miles-by-KC/actions/runs/52378854843) and [mileage regression checks](https://github.com/kcmrshll9-ux/Miles-by-KC/actions/runs/52378854496) passed. The exact APK comes from the Android test artifact in that native workflow. The first phone test did not start recording; the displayed wording was reported by the driver and is now covered by 23 local rule checks. Successful automatic start/stop, the notification's ongoing flag and removal behavior, lock-screen/power management and road mileage still require physical-device verification.

**Test while parked first.** See the [device acceptance checklist](https://github.com/kcmrshll9-ux/Miles-by-KC/blob/4d74349d61947239fd7b625274707f22cca308df/docs/UBER_AUTO_SHIFT_PREVIEW.md). Do not rely on an unconfirmed automatic shift for tax mileage. If the online or offline signal is missed, use the manual start/stop buttons. This release does not replace the stable app or include an iPhone installer. Miles by KC is independent and not affiliated with Uber.
