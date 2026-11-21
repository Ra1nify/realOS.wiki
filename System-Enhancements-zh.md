# 系统底层增强

| 项目 | 内容 |
| --- | --- |
| 模块标识 | `featureswitch` · `mediaprovider` · `fido` · `intentroute` |
| 应用包名 | `system` · `com.android.settings` · `com.oplus.wallpapers` · `com.android.providers.media.module` |
| 应用来源 | 系统内置 / AOSP |
| 作用进程 | `system_server` · 设置 |
| 文档语言 | [English](System-Enhancements) · 简体中文 |

---

## 功能

- **隐藏特性开关（`featureswitch`）**：staging
- **媒体选择器（`mediaprovider`）**：解除系统相册选择器（Photo Picker）单次选择张数上限，保留原始媒体元数据。
- **FIDO 密钥重定向（`fido`）**：重定向并规范化 WebAuthn 通行密钥二维码扫描跨端验证意图。
- **意图路由对齐（`intentroute`）**：规范化第三方应用 Deep Link 唤起路径，跳过冗余拦截与过渡跳转。

---

## 注意事项

- `fido` 与 `intentroute` 作用于 Android `system_server`，对整机应用全局生效。

---

## 常见问题

N/A
