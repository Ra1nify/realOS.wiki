# System Navigation

| Name | Contents |
| --- | --- |
| Scope | `navigation` |
| Language | English · [简体中文](Navigation-zh) |

| AppName | Package | Verified Version |
| --- | --- | --- |
| System UI | `com.android.systemui` | 17.99.02 |
| Settings | `com.android.settings` | 17.0.0 |
---

## Features

- **Visual Tuning**: Navbar icon replacement (multiple styles, custom PNG import); droplet and glow customization (color, shadow tint/opacity, outline stroke); predictive back visual indicators.
- **Haptic Tuning**: Haptic feedback tuning for navigation gestures.
- **Logic Tuning**: Edge gesture redirection and predictive back behavior.
- **Misc Tuning**: Fullscreen conflict handling and extra options.

---

## Notes

- Changes apply instantaneously via cross-process SharedPreferences without restarting SystemUI.
- The back action only triggers inside the active gesture zone; exclusion zones block it.

---

## FAQ

N/A
