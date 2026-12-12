# Device Space Bridge

| Name | Contents |
| --- | --- |
| Scope | `mydevices` |
| Language | English · [简体中文](MyDevices-zh) |

| AppName | Package | Verified Version |
| --- | --- | --- |
| Device Space | `com.heytap.mydevices` | 17.25.20 |
| Android System | `android` | 17 |
| Home Assistant | `io.homeassistant.companion.android` | 2026.11.2-full |
---

## Features

- **Expose System Device Controls API**: Publishes system controls for projection into Device Space.
- **Inject Third-Party Control Providers**: Installed ControlsProviderService providers are listed in Select Device Type.
- **Project Selected Devices**: Only selected devices are projected to Device Space.
- **Sync Home Assistant Device Sensors**: Collects read-only sensors and device ownership from the Home Assistant app.
- **Allow Background Controls Binding**: Lets realOS and Device Space bind ControlsProviderService past the Hans background restriction.

---

## Notes

- Restart Device Space after provider changes.
- Runs in the Device Space host process and `system_server`.

---

## FAQ

N/A
