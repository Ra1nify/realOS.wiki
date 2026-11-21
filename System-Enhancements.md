# System Enhancements

| Name | Contents |
| --- | --- |
| Scopes | `featureswitch` · `mediaprovider` · `fido` · `intentroute` |
| Packages | `system` · `com.android.settings` · `com.oplus.wallpapers` · `com.android.providers.media.module` |
| Source | System ROM / AOSP |
| Process | `system_server` · Settings |
| Language | English · [简体中文](System-Enhancements-zh) |

---

## Features

- **Feature Switch (`featureswitch`)**: staging
- **Media Provider (`mediaprovider`)**: Bypasses Photo Picker selection count limits and preserves original file metadata during picker transport.
- **FIDO Passkey Routing (`fido`)**: Normalizes WebAuthn and passkey QR scan intents across browsers and authenticator services.
- **Intent Route Normalization (`intentroute`)**: Streamlines third-party app launch deep links and eliminates redundant intermediate redirect activities.

---

## Notes

- `fido` and `intentroute` operate within `system_server` and apply system-wide.

---

## FAQ

N/A
