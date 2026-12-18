# WinBridge Store

WinBridge 应用商店的资产仓库：提供 Wine 运行时资源整合包、按需单组件包、Windows 应用安装包与浏览器扩展清单。

## 快速开始

- **新安装 / 重装（推荐）**：到 [Release v3（运行时整合包）](https://github.com/YangRQ-2006/winbridge-store/releases/tag/v3) 下载 `winbridge-assets-full.zip`（**不要解压**），在 WinBridge「设置 → 资产健康检查 → 导入整合包」中选择该 zip。
- **只缺单个组件**：到 [Release v2（单组件包）](https://github.com/YangRQ-2006/winbridge-store/releases/tag/v2) 按需下载对应的 `.tzst`（旧组件包全部保留，未删除）。
- **中文字体**：`chinese-fonts.tzst` 位于 [v3](https://github.com/YangRQ-2006/winbridge-store/releases/tag/v3)，应用内也会按需自动下载。

## Release 标签说明

| Release | 内容 | 归档策略 | 下载地址 |
|---------|------|----------|----------|
| **v3** | **运行时整合包（推荐）**：`winbridge-assets-full.zip`（334 MB，36 个资产 + `SHA256SUMS.txt`）、`chinese-fonts.tzst`、`box64-0.4.0.tzst` | 当前主发布，持续更新 | [Release v3](https://github.com/YangRQ-2006/winbridge-store/releases/tag/v3) |
| **v2** | **运行时单组件包（按需）**：13 个独立 `.tzst` —— 容器模板、PulseAudio、DXVK 2.4.1、D8VK 1.0、VKD3D 2.14.1、Direct3D/DirectMusic/DirectPlay/DirectShow、VC++ 2005/2010、WMDecoder、XAudio | 旧版保留，不删除 | [Release v2](https://github.com/YangRQ-2006/winbridge-store/releases/tag/v2) |
| **v1** | **Windows 应用安装包 + 旧版合集**：13 款应用（7-Zip、Firefox、VLC、LibreOffice、Notepad++、Paint.NET 等）+ 旧版 `winlator_assets.zip` | 历史保留，不删除 | [Release v1](https://github.com/YangRQ-2006/winbridge-store/releases/tag/v1) |
| **v4** | **浏览器扩展（清单 + 安装包）**：uBlock Origin、AdGuard、沉浸式翻译、Vue/React DevTools、Privacy Badger、HTTPS Everywhere、Todoist 等扩展的 zip 安装包随仓库 `extensions/packages/` 托管，经 Edge 商店 / 官方发布渠道获取 | 清单 + zip 包 | [Release v4](https://github.com/YangRQ-2006/winbridge-store/releases/tag/v4) |
| **v5** | **办公软件安装包**：SoftMaker FreeOffice 2024（`SoftMaker-FreeOffice-2024.msi`，114 MB，官方数字签名有效）与 WPS Office（`WPS_Setup_X64_23122.exe`，298 MB，官方数字签名有效）的官方安装包，均来自厂商官方源站；校验值见 `apps/apps-office.json` | 当前维护 | [Release v5](https://github.com/YangRQ-2006/winbridge-store/releases/tag/v5) |

> 说明：`/releases/latest` 可能指向无附件的 v4；下载整合包请直接使用上面的 **v3** 链接。

## 仓库结构

```
winbridge-store/
├── apps/                    # Windows 应用清单
│   ├── apps-developer.json  # 开发者工具（Notepad++, Sublime Text 等）
│   ├── apps-media.json      # 媒体工具（VLC, foobar2000 等）
│   ├── apps-office.json     # 办公软件（LibreOffice, SumatraPDF 等）
│   └── apps-utilities.json  # 实用工具（7-Zip, Everything 等）
├── assets/                  # Wine 资产清单
│   ├── assets-core.json     # 核心组件（Box64、容器模板、PulseAudio）
│   ├── assets-graphics.json # 图形组件（DXVK、D8VK、VKD3D）
│   └── assets-runtime.json  # 运行时组件（VC++、DirectX 等）
├── extensions/              # 浏览器扩展清单
│   ├── extensions-adblock.json
│   ├── extensions-developer.json
│   ├── extensions-privacy.json
│   ├── extensions-productivity.json
│   ├── extensions-translate.json
│   └── packages/            # 扩展 zip 安装包（清单 file 字段直链）
├── icons/                   # 图标资源
│   ├── apps/                # 应用图标
│   ├── assets/              # Wine 组件图标
│   └── extensions/          # 浏览器扩展图标
└── README.md
```

## 清单与 Release 的对应关系

- `assets-core.json`：`box64-0.4.0.tzst` → **v3**；`container_pattern-1.0.tzst`、`pulseaudio-16.1.tzst` → **v2**
- `assets-graphics.json`：`dxvk-2.4.1.tzst`、`d8vk-1.0.tzst`、`vkd3d-2.14.1.tzst` → **v2**
- `assets-runtime.json`：`direct3d / directmusic / directplay / directshow / vcrun2005 / vcrun2010 / wmdecoder / xaudio` → **v2**
- `apps-office.json`：SoftMaker FreeOffice 2024（appId 810021）、WPS Office（appId 810022）→ **v5**
- 更完整的 GPU 驱动（Turnip / Vortek / Virgl / Zink / Gladio）、DXVK/VKD3D 3.0.1、cnc-ddraw 6.6、Wine Mono/Gecko、rootfs 与字体包统一包含在 **v3 整合包** 中。

## 使用说明

### Wine 组件

Wine 组件用于在 Android 设备上运行 Windows 程序：

- **Box64** — x86_64 指令转译器
- **Container Pattern** — Wine 容器模板
- **PulseAudio** — 音频服务
- **DXVK / D8VK / VKD3D** — DirectX → Vulkan 转换层
- **GPU Drivers** — 高通 Turnip / 联发科 Vortek 驱动（v3 整合包）
- **Runtime** — VC++、Direct3D 等运行时

### Windows 应用

预打包的 Windows 应用安装包，可直接在 WinBridge 中安装运行：

- **办公软件** — LibreOffice、SumatraPDF、SoftMaker FreeOffice 2024、WPS Office 等（FreeOffice / WPS 安装包由 Release v5 提供）
- **媒体工具** — VLC、IrfanView 等
- **开发者工具** — Notepad++、Sublime Text 等
- **实用工具** — 7-Zip、Everything、Process Explorer 等

### 浏览器扩展

为 WinBridge 内置浏览器提供的扩展（清单 + 仓库内 zip 安装包）：

- **广告拦截** — uBlock Origin、AdGuard
- **翻译工具** — 沉浸式翻译（Google 翻译暂无官方 Edge 包，暂未提供下载）
- **开发者工具** — Vue.js devtools、React Developer Tools、JSON Formatter
- **隐私保护** — Privacy Badger、HTTPS Everywhere
- **效率工具** — Todoist（Notion Web Clipper 暂无官方 Edge 包，暂未提供下载）

扩展清单位于 `extensions/extensions-*.json`，安装包位于 `extensions/packages/<id>.zip`，条目中带有 `size` 与 `sha256` 校验值。

## 许可证

MIT License