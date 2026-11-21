# Navigation & Gestures

| Name | Contents |
| --- | --- |
| Scope | `navigation` |
| Package | `com.android.systemui` · `com.android.settings` |
| Source | System ROM |
| Process | `com.android.systemui` · `com.android.settings` |
| Language | English · [简体中文](Navigation-zh) |

---

## Features

- **Navbar Icon Replacement**: Customizable navigation button styles (Dot arrow without stem, Dot arrow with stem, Solid triangle, Triangle outline, Custom PNG icon import).
- **Droplet & Glow DIY**: Custom droplet ripple color, shadow tint/opacity, outline stroke color/width/alpha.
- **Predictive Back Customization**: Enhanced predictive back visual indicators and edge gesture redirection.
- **Settings Page Injection**: Directly injects the "Navigation Appearance" sub-page into ColorOS Settings (`com.android.settings`) with hot-reloading.

---

## Notes

- Changes apply instantaneously via cross-process SharedPreferences without restarting SystemUI.

---

## FAQ

N/A
