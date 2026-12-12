# 设备空间联动

| 项目 | 内容 |
| --- | --- |
| 模块标识 | `mydevices` |
| 文档语言 | [English](MyDevices) · 简体中文 |

| 应用名称 | 包名 | 已验证版本 |
| --- | --- | --- |
| 设备空间 | `com.heytap.mydevices` | 17.25.20 |
| Android 系统 | `android` | 17 |
| Home Assistant | `io.homeassistant.companion.android` | 2026.11.2-full |
---

## 功能

- **开放系统设备控制接口**：发布系统控制项，供设备空间投影显示。
- **注入第三方控制提供方**：已安装的 ControlsProviderService 提供方在「选择设备类型」中列出。
- **投影所选设备**：仅所选设备投影到设备空间。
- **同步 Home Assistant 设备传感器**：从 Home Assistant 应用采集只读传感器与设备归属。
- **允许后台 Controls 绑定**：绕过 Hans 后台限制，允许 realOS 与设备空间绑定 ControlsProviderService。

---

## 注意事项

- 提供方变更后重启设备空间。
- 运行于设备空间宿主进程与 `system_server`。

---

## 常见问题

N/A
