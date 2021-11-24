There are 2 common types of pens:
* **Capacitive pens** work the same way as your fingers when you touch the screen. Pressure and palm rejection options are unavailable for capacitive pens.
* **Active pens** are high sensitive electronic devices like `Apple Pencil`, `Samsung S-Pen`, `HUAWEI M-Pencil`, `Xiaomi Smart Pen` and some `Wacom` products. They support pressure, palm rejection and may have additional buttons and unique features (like double tap for Apple Pencil).

Pixel Studio supports both types of pens. If you're using an active pen, you can open `Settins/Pen Settings` to setup it. No additional setup for capacitive pens is required.

Notes:
* Pixel Studio doesn't support double tap for Apple Pencil ([bug on Unity side](https://issuetracker.unity3d.com/issues/ios-unity-doesnt-support-apple-pencil-2nd-gen-double-tap-feature))
* Pixel Studio has limited support for pens in Microsoft Windows. To use a pen, install drivers and then disable `Windows Ink` option. Alternatively, you can switch your pen to `Mouse Mode`. Pressure and palm rejection options are unavailable ([bug on Unity side](https://fogbugz.unity3d.com/default.asp?1381551_u040aucdrarvm9bu)).

Tested pens:
* Samsung S-Pen (Android)
* Apple Pencil 1/2 (iOS)
* Wacom (Windows, `Windows Ink` disabled)
* XP-PEN (Windows, `Windows Ink` disabled)