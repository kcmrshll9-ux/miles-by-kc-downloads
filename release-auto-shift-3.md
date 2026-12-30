# Miles by KC — Uber Auto Shift Test 3

Experimental Android preview, separate from the regular Miles by KC app.

**What's changed**
- Auto Shift stays armed after ending an automatic shift, ready for the next Uber online notification.
- Manual End saves the current shift; it won't immediately restart from the same online notification. If still online, it waits for a confirmed offline transition or an explicit disarm/re-arm.
- The recorder periodically checks the exact ongoing Uber online notification to recover a missed online callback. Ambiguous offline signals do not automatically end a shift.
- Starting a manual trip while armed requires explicitly disarming first. Notification access and the visible armed recorder remain opt-in. If Android stops the recorder or the phone restarts, check status and re-arm as needed.

**Testing:** Native notification rules, Flutter data/controller tests, mileage checks, Android build and emulator recording/recovery tests passed. Actual Uber repeat-shift and automatic stop behavior on the driver's phone remain to be verified. Test while parked: arm once, go online, end the shift/offline, go online again; confirm both separate trips are saved. Review the mileage log before tax use.

Android 8 or newer. This is the experimental test app (Version 0.1.7-test), not the regular app. If installation reports a signing conflict, first export a complete backup from the older Test app before removing it. Leave the regular app installed. SHA-256 checksum included.
