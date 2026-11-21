# System Fonts

| Name | Contents |
| --- | --- |
| Scope | `font` |
| Package | `com.android.settings` |
| Source | System ROM |
| Process | `com.android.settings` |
| Language | English · [简体中文](Fonts-zh) |

---

## Features

- **Font Sideloading**: Import local `.ttf` / `.otf` font files directly into the system font list.
- **Card Replacement**: Replaces the stock "More fonts" theme-store entry card in Settings with imported font cards.
- **Instant System Application**: Applies fonts directly through ColorOS's system font manager service without root reboots.
- **Integrity Validation**: Verifies font header integrity and rejects malformed files before importing.

---

## Notes

- TTC/WOFF formats are not supported by the underlying Android font rasterizer; use standard TTF or OTF.

---

## FAQ

N/A
