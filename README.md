# Meizu StarV View — Pocket XR 3DoF 空间桌面适配版

本项目为 **星纪魅族 StarV View** AR 眼镜提供 **3DoF 空间悬停桌面** 与 **3D 观影适配**，基于开源项目 [Pocket XR](https://github.com/pocket-xr/pocket-xr)（GPL-3.0）修改编译。

> **致谢与声明**：本项目由 **Google Gemini** 协助完成开发、调试与编译。

支持在一加、小米、OPPO、vivo、三星、荣耀、摩托罗拉等任意支持 **USB-C DP 视频输出** 的安卓手机/平板（Android 11+，arm64-v8a）上运行，无需魅族手机即可体验 3DoF 多窗口悬停、手机触控板/飞鼠操控与 3D 观影。

---

## ✨ 功能特性
- **原生 3DoF 头部追踪**：支持悬停模式、平滑跟随与自动静态零偏校准，画面稳定不漂移。
- **3D 模式自动跟随**：开启 StarV View 眼镜自身 3D 模式后，Pocket XR 自动切换双目立体渲染；关闭眼镜 3D 自动恢复全宽 2D。
- **多窗口空间桌面 + 手机触控板/飞鼠**：支持在 3D 空间中悬停运行任意安卓 App（浏览器、B站、爱优腾、VLC 等）。

---

## 📥 下载与安装

请前往右侧 **[Releases](../../releases)** 页面下载编译好的 **`PocketXR-StarV-View.apk`**（同页面附完整 APK 对应源码压缩包 `PocketXR-StarV-View-source.zip`）。

### 使用步骤
1. **安装并启动 Shizuku**：
   - 手机连上 Wi-Fi，在开发者选项中开启 **USB 调试** 与 **无线调试**，配对并启动 Shizuku。
   - *ColorOS / 一加 / OPPO 用户注意*：请在开发者选项最底部开启 **禁止权限监控**（若提示“受限制的设置”，在应用管理右上角 `⋮` 点“允许受限制的设置”）。
   - *小米 / 红米用户注意*：请开启 **USB 调试（安全设置）**。
2. **安装并授权 Pocket XR**：
   - 安装 `PocketXR-StarV-View.apk`，打开后授予 **Shizuku 权限**。
   - 用全功能 Type-C 线连接 StarV View，系统弹出 USB 设备访问提示时勾选默认并点 **允许**。
3. **首次静态零偏校准（仅需一次）**：
   - 首次连接进入空间桌面后，将 StarV View **平放在稳固的桌面上静置 5–10 秒**，待 Pocket XR 自动学完并永久保存静态陀螺仪零偏后即可戴上使用，此后每次连接无需重复静置。

### 2D / 3D 观影说明
- **日常 2D 多窗口**：眼镜保持 2D 模式即可。
- **看左右 3D（SBS）电影**：直接开启 **StarV View 眼镜自身的 3D 模式**，Pocket XR 会自动进入双目 3D；再开启播放器窗口的“视频 3D”即可观看立体画面。退出 Pocket XR 回到手机普通桌面时，关闭眼镜 3D 即可恢复正常单屏。

---

## 📄 开源协议与免责声明

- 本项目基于 [pocket-xr/pocket-xr](https://github.com/pocket-xr/pocket-xr) 修改，遵循原项目的 **GNU General Public License v3.0 (GPL-3.0)** 协议发布，详见 [LICENSE](LICENSE)。
- 本仓库仅提供基于开源项目的适配编译产物及对应源码，不提供任何厂商私有协议文档或官方固件，仅供个人学习与交流使用。
