# Uber Auto Shift • Android preview

Experimental opt-in feature for Android 8 or newer. Install **Miles-by-KC-0.1.6-Auto-Shift-Test.apk** separately from the stable app. It is debug-signed and uses a separate Android application identity/database. Finish any running shift and save a full JSON backup first. If Android reports a signing conflict with an older Test app, do not uninstall it without backing up its records.

## What changed
- Under Track → Uber Auto Shift, explicitly allow Android Notification Access and arm the feature once while Miles is visible.
- When the official Uber Driver ongoing online notification matches the supported status text, the armed service starts GPS capture. When the observed notification is canceled by the Uber app, a quiet-window check attempts to end the shift, saves it for review, and returns to armed idle. GPS is not subscribed while waiting.
- No Uber credentials, microphone, accessibility service or background-location permission. Android's Notification Access grant is broad; Miles filters locally and does not store notification content. Manual controls remain available. Re-arm after reboot/force-stop, and check recording before driving.

## Verification and limitations
Source: [draft PR #22](https://github.com/kcmrshll9-ux/Miles-by-KC/pull/22), exact commit [27402c2e3c7015a79ff73df039375613bd1ae806](https://github.com/kcmrshll9-ux/Miles-by-KC/commit/27402c2e3c7015a79ff73df039375613bd1ae806).

[Native phone builds and automated tests](https://github.com/kcmrshll9-ux/Miles-by-KC/actions/runs/52370008687) and [mileage regression checks](https://github.com/kcmrshll9-ux/Miles-by-KC/actions/runs/52370008642) passed. The exact APK comes from the Android test artifact in that native workflow. Android real Uber status wording, notification removal behavior, lock-screen/power management and road mileage have not been verified on a physical device.

**Test while parked first.** See the [device acceptance checklist](https://github.com/kcmrshll9-ux/Miles-by-KC/blob/27402c2e3c7015a79ff73df039375613bd1ae806/docs/UBER_AUTO_SHIFT_PREVIEW.md). Do not rely on an unconfirmed automatic shift for tax mileage. If the online or offline signal is missed, use the manual start/stop buttons. This release does not replace the stable app or include an iPhone installer. Miles by KC is independent and not affiliated with Uber.
