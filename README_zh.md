<div align="center">

<img src="assets/icon.png" width="120" alt="Keelmark 刻舟图标" />

# ⛵ Keelmark 刻舟 v2.1

**Android 私密视频浏览器、全站嗅探下载器（`yt-dlp`）与隐藏加密保险箱**

<p>
  <a href="https://github.com/yukariamezawa-ai/kezhou/releases/latest">
    <img src="https://img.shields.io/github/v/release/yukariamezawa-ai/kezhou?color=0ea5e9&style=for-the-badge&logo=android" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-34d399?style=for-the-badge&logo=android" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/Package-com.keelmark.app-8b5cf6?style=for-the-badge" alt="Package ID" />
  <img src="https://img.shields.io/badge/License-GPLv3-f59e0b?style=for-the-badge" alt="GPLv3" />
</p>

**[ 🇬🇧 English ](README.md)** &nbsp;|&nbsp; **[ 🇨🇳 简体中文 ](README_zh.md)** &nbsp;|&nbsp; **[ 🌐 官网着陆页 ](https://yukariamezawa-ai.github.io/kezhou/)** &nbsp;|&nbsp; **[ 💎 终身 VIP ](https://www.patreon.com/AmezawaYukari/posts/lumen-pro-access-173920520)**

<br/>

<img src="assets/demo.gif" width="320" alt="Keelmark 实机功能演示" />

<br/>

[📥 下载新版 APK](#-download) · [🌟 核心功能](#-highlights) · [💎 试用与 VIP](#-free-vs-pro) · [❓ 常见问题](#-faq)

</div>

---

## ☕ 真实定位：把私密浏览、全站抓包下载与本地隐藏保险箱合二为一

如果你平时需要在手机上**无痕看片、一键嗅探下载 1000+ 网站的视频（含社交平台、海外视频站与私密站点），并且绝对不想让下载内容出现在系统相册和微信选图里**，Keelmark 刻舟把整套链路打包进了一个仅 **23.32 MB** 的轻量安卓客户端。

在 **v2.0 / v2.1** 中，底层采用模块化 Kotlin + 内嵌 **Python 3.13 (`yt-dlp 2026.12.6`)** 重构，前台保留**低调的暗黑浏览器外壳（日常别人借手机或瞄一眼完全不露馅）**，真实离线媒体库则藏在系统相册不可见的 `.nomedia` 私有沙盒中：

1. **默认无痕浏览器 + 全站视频嗅探下载**：默认不留 Cookie 与浏览痕迹，支持移动/桌面 UA 切换与一键清痕；浏览任意视频页自动嗅探流媒体，内置 `yt-dlp` 支持 `4K` / `1080p` / `720p` / 纯音频下载，并支持规则热更新。
2. **系统相册彻底不可见的 `.nomedia` 隐私沙盒**：所有离线视频与 `16:9` 封面仅存放在应用私有隔离目录，系统图库、Google 相册、微信/QQ 选图完全扫不到；也支持将手机里的私密视频导入保险箱隐藏。
3. **前台低调外壳防社死 + 隐藏暗号 + 一键粉碎**：**设置 → 关于 → 版本号连点 5 次**，或地址栏输入 `keelmark://vault`（旧暗号 `kezhou://vault` 同样可用）进入隐藏保险箱；支持 `FLAG_SECURE` 最近任务防窥与防截屏、文件头覆写一键粉碎，以及口令加密的 `.keelmark` 备份迁移。

---

## 📱 实机界面预览

<div align="center">
  <table>
    <tr>
      <td align="center" width="20%">
        <b>1. 低调无痕浏览器</b><br/>
        <img src="assets/screenshots/01_explore_home.png" width="100%" alt="低调无痕浏览器" />
      </td>
      <td align="center" width="20%">
        <b>2. 离线片库与封面</b><br/>
        <img src="assets/screenshots/02_inspo_board.png" width="100%" alt="离线片库与封面" />
      </td>
      <td align="center" width="20%">
        <b>3. 清晰度嗅探下载</b><br/>
        <img src="assets/screenshots/06_ai_candidates.png" width="100%" alt="清晰度嗅探下载" />
      </td>
      <td align="center" width="20%">
        <b>4. 挖孔安全播放器</b><br/>
        <img src="assets/screenshots/05_shot_detail.png" width="100%" alt="挖孔安全播放器" />
      </td>
      <td align="center" width="20%">
        <b>5. 隐藏保险箱与粉碎</b><br/>
        <img src="assets/screenshots/04_decoy_disguise.png" width="100%" alt="隐藏保险箱与粉碎" />
      </td>
    </tr>
  </table>
</div>

---

## <a id="highlights"></a>🌟 核心功能亮点

### 🌐 1. 无痕浏览器 + 全站视频流嗅探（yt-dlp）
* **默认无痕不留痕**：默认开启无痕策略，尽量不留本地 Cookie 与缓存；支持随时切换桌面版网页、折叠屏无缝不重载，以及一键彻底清除浏览数据。
* **1000+ 站点高清提取**：内置 Python 3.13 + `yt-dlp 2026.12.6` 引擎，适配主流视频站、社交媒体及各类海外视频网页，自动弹出 `4K` / `1080p` / `720p` / 音频候选流。
* **免发版规则热更新**：站点解析策略变化时，直接在「设置 → 关于」即可检查并热更新规则包，无需苦等新版 APK。

### 🛡️ 2. 系统相册不可见的 `.nomedia` 隐私沙盒
* **与系统图库物理隔离**：离线视频及封面缓存均写入带 `.nomedia` 隔离的私有沙盒，系统相册、文件管理默认分类和聊天软件选图完全看不见。
* **本地视频导入与按需导出**：支持把手机相册里不想暴露的本地视频直接导入保险箱；需要时也可单条或批量导出到 `Movies/Keelmark` 或指定目录。
* **本地 ExoPlayer 离线播控**：支持倍速播放、横竖屏旋转与全面屏挖孔安全区适配，离线流畅播放不卡顿。

### 🔐 3. 前台防社死外壳 + 暗号门禁 + 彻底粉碎
* **前台低调不露馅**：日常打开呈现为极简暗黑浏览器界面，外人借用手机或瞥见屏幕不易尴尬。
* **双暗号呼出隐藏空间**：前往 **设置 → 关于** 连续点击版本号 5 次，或在地址栏直接输入 `keelmark://vault`（兼容旧版 `kezhou://vault`）进入隐私媒体库。
* **防窥截屏 & 文件头覆写粉碎**：开启「隐藏最近任务预览（`FLAG_SECURE`）」后，多任务后台自动遮挡画面并禁止截屏；「粉碎」会先对文件头覆写归零再删除，防止恢复；支持 `.keelmark` 加密导出换机迁移。

---

## <a id="free-vs-pro"></a>💎 免费体验与 VIP 权益

> 新设备开箱默认接入 `https://kezhou-quota-worker.yukariamezawa.workers.dev`，享有 **30 天无限次免费离线下载体验**（前 23 天完全静默无打扰，最后 7 天仅在离线保存时显示单行提示）。

| 功能特性 | 免费版（30 天无限体验） | 终身 VIP（`KB-...` · [Patreon 获取](https://www.patreon.com/AmezawaYukari/posts/lumen-pro-access-173920520)） |
| :--- | :---: | :---: |
| **默认无痕浏览器、UA 切换与一键清痕** | ✅ **完整开放** | ✅ **完整开放** |
| **`.nomedia` 隐藏保险箱与本地安全播放器** | ✅ **完整开放** | ✅ **完整开放** |
| **本地视频导入、文件头覆写粉碎与 `.keelmark` 加密备份** | ✅ **完整开放** | ✅ **完整开放** |
| **全站嗅探离线下载（`yt-dlp`）** | **30 天无限次免费体验** | 🌟 **永久无限次下载（$9.99 买断）** |
| **4K / 高码率清晰度提取** | 体验期内可用 | 🌟 **永久无限制** |

---

## <a id="download"></a>📥 下载与安装指引

> 🆕 **v2.1.0 正式发布** — 启用全新统一包名 **`com.keelmark.app`**，全渠道统一正式签名；修复折叠屏开合导致浏览器重载的问题；更新内置 `yt-dlp 2026.12.6` 引擎；新设备默认享 **30 天无限免费体验**（前 23 天静默，剩余 ≤7 天离线缓存单行提醒）。

| 安装包文件名 | 适用 CPU 架构 | `versionCode` | 文件大小 | 下载链接 |
| :--- | :--- | :---: | :---: | :--- |
| **`Keelmark-v2.1.0-arm64-v8a.apk`** | **arm64-v8a**（主流 64 位安卓手机首选） | `201000004` | **23.32 MB** | [👉 直接下载](https://github.com/yukariamezawa-ai/kezhou/releases/download/v2.1.0/Keelmark-v2.1.0-arm64-v8a.apk) |
| **`Keelmark-v2.1.0-universal.apk`** | `arm64-v8a` + `x86_64`（真机 + 电脑模拟器通用） | `201000000` | **31.72 MB** | [👉 直接下载](https://github.com/yukariamezawa-ai/kezhou/releases/download/v2.1.0/Keelmark-v2.1.0-universal.apk) |

<details>
<summary><b>🔍 查看安装包 SHA-256 校验值（防篡改核验）</b></summary>

```text
FFCA8F8822E3EDD5DE9D3F5F6680CEECC38E812193770C3F493ED3B61AC62695  Keelmark-v2.1.0-arm64-v8a.apk
D8A2AA5FF1A0526D52FF58EFB24C7064D0402E5237E1E307927492D82C811BA3  Keelmark-v2.1.0-universal.apk
```
</details>

---

## <a id="faq"></a>❓ 常见问题

<details>
<summary><b>Q1：从旧包名 <code>com.kezhou.lumen</code>（v1.9.x / v2.0.x）如何迁移到 v2.1.0？</b></summary>
<br/>
自 <b>v2.1.0</b> 起统一启用新包名 <code>com.keelmark.app</code> 与全渠道统一正式签名，可与旧版并存安装：在旧版「设置」导出 <code>.keelmark</code> 加密备份 → 安装 <code>v2.1.0</code> 导入恢复 → 卸载旧版即可。
</details>

<details>
<summary><b>Q2：为什么离线下载后在系统相册里看不到视频？</b></summary>
<br/>
这是刻舟的核心隐私保护设计。所有离线视频和封面均隔离保存在带 <code>.nomedia</code> 的应用私有沙盒中，彻底防止混入系统相册、云相册或微信发图列表。如需导出，可在条目菜单中随时手动导出到系统相册或指定文件夹。
</details>

<details>
<summary><b>Q3：如何打开隐藏的私密保险箱？</b></summary>
<br/>
前往 <b>设置 → 关于</b>，连续点击版本号区域 5 次，或在浏览器地址栏输入 <code>keelmark://vault</code>（兼容旧版 <code>kezhou://vault</code>）即可直接进入隐藏保险箱。
</details>

---

## 📜 致谢与免责声明

- 解析引擎底层基于开源项目 **[yt-dlp](https://github.com/yt-dlp/yt-dlp)**（`2026.12.6`）与 Chaquopy Python 3.13 运行时构建。
- 本项目遵循 **GNU General Public License v3.0 (GPLv3)** 协议开源分发。
- **免责声明**：本软件为个人隐私浏览器、离线媒体保存与本地加密保险箱工具，仅供合法个人备份与离线观看使用；请遵守当地法律法规、版权规定及目标网站服务条款。

---

<div align="center">

**[ 🇬🇧 English ](README.md)** &nbsp;|&nbsp; **[ 🇨🇳 简体中文 ](README_zh.md)**

</div>
