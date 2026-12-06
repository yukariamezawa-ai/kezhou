<div align="center">

<img src="assets/icon.png" width="120" alt="Keelmark 刻舟图标" />

# ⛵ Keelmark 刻舟 2.0

**专为视频创作者与视觉灵感收集者打造的美学浏览器、智能看板与隐私保险箱**

<p>
  <a href="https://github.com/yukariamezawa-ai/kezhou/releases/latest">
    <img src="https://img.shields.io/github/v/release/yukariamezawa-ai/kezhou?color=0ea5e9&style=for-the-badge&logo=android" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-34d399?style=for-the-badge&logo=android" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/Package-com.keelmark.app-8b5cf6?style=for-the-badge" alt="Package ID" />
  <img src="https://img.shields.io/badge/License-GPLv3-f59e0b?style=for-the-badge" alt="GPLv3" />
</p>

**[ 🇬🇧 English ](README.md)** &nbsp;|&nbsp; **[ 🇨🇳 简体中文 ](README_zh.md)** &nbsp;|&nbsp; **[ 🌐 官网着陆页 ](https://yukariamezawa-ai.github.io/kezhou/)**

<br/>

<img src="assets/demo.gif" width="320" alt="Keelmark 2.0 实机功能演示" />

<br/>

[📥 下载新版 APK](#-download) · [🌟 核心功能](#-highlights) · [💎 配额与授权](#-free-vs-pro) · [❓ 常见问题](#-faq)

</div>

---

## ☕ 从 Lumen Browser 到 Keelmark 刻舟 2.0

日常在即梦、可灵、B站、YouTube、Runway、场库浏览运镜与参考短片时，你真正需要的不是充斥广告的下载器，而是一个**浏览无干扰、一键识别高画质音视频流、自动保留封面预览、且所有离线素材严格隔离在私密沙盒中**的创作灵感工作台。

在 **v2.0.0** 中，原 **Lumen Browser** 正式品牌升级为 **Keelmark 刻舟 2.0**（继续保留原包名 `com.kezhou.lumen`，老版本可无缝覆盖升级，数据不丢失）。底层采用模块化 Kotlin + 内嵌 Python 3.13 (`yt-dlp`) 引擎重构，`arm64-v8a` 安装包体积从 67.1 MB 压缩至 **23.31 MB**（瘦身 **65%**）：

1. **Prism Noir 2.0 全新暗夜磨砂视觉**：统一深色 BottomSheet 弹窗、极简地址栏、主页灵感门户直达卡与流畅动效。
2. **多候选清晰度直采引擎**：内置 Python 3.13 + `yt-dlp` 解析引擎并支持热更新规则包，自动提取多分辨率画面与音频轨，真实进度实时反馈。
3. **16:9 实体封面看板 & 隐私保险箱**：全新 `VaultThumbnailCache` 自动落盘视频封面；支持 `.keelmark` 加密导出导入（含密码强度提示）、全面屏挖孔安全区播放器、连续点击版本号 5 次开启私密保险箱与一键粉碎防护。

---

## 📱 v2.0.0 实机界面预览

<div align="center">
  <table>
    <tr>
      <td align="center" width="20%">
        <b>1. AI 创作门户</b><br/>
        <img src="assets/screenshots/01_explore_home.png" width="100%" alt="AI 创作门户" />
      </td>
      <td align="center" width="20%">
        <b>2. 灵感看板与封面</b><br/>
        <img src="assets/screenshots/02_inspo_board.png" width="100%" alt="灵感看板" />
      </td>
      <td align="center" width="20%">
        <b>3. 智能候选采摘窗</b><br/>
        <img src="assets/screenshots/06_ai_candidates.png" width="100%" alt="智能候选采摘" />
      </td>
      <td align="center" width="20%">
        <b>4. 挖孔安全播放器</b><br/>
        <img src="assets/screenshots/05_shot_detail.png" width="100%" alt="安全播放器" />
      </td>
      <td align="center" width="20%">
        <b>5. 私密保险箱</b><br/>
        <img src="assets/screenshots/04_decoy_disguise.png" width="100%" alt="私密保险箱" />
      </td>
    </tr>
  </table>
</div>

---

## <a id="highlights"></a>🌟 核心功能亮点

### 🎬 1. 沉浸式 AI 视觉浏览器 + 灵感看板
* **精选门户网格**：首页直达 **可灵 AI · Kling**、**即梦 · Dreamina**、**Bilibili · 拉片**、**YouTube · 4K**、**场库 · 新片场**、**Runway Watch**；
* **智能采摘胶囊**：浏览视频页自动触发多候选媒体流列表，清晰展示分辨率、音轨与缩略图；
* **AI 自动归类整理**：可配置自定义 OpenAI 兼容接口（密钥通过 Android Keystore AES-GCM 加密存储），一键结构化标签并筛选看板内容。

### ⚡ 2. 轻量高能 Python 解析引擎 + 云端配额同步
* **极致轻量体积**：`Keelmark-v2.0.0-arm64-v8a.apk` 仅 **23.31 MB**，启动更快、内存占用更低；
* **免发版规则热更**：在「设置 → 关于」即可检查并应用远端解析规则包；
* **开箱即用云端授权**：默认接入 `https://kezhou-quota-worker.yukariamezawa.workers.dev`，新设备默认享 **30 天无限免费体验**（前 23 天完全静默无打扰，剩余 ≤7 天开始在离线缓存时显示单行提示），支持在设置中兑换 `KB-...` 永久解锁。

### 🛡️ 3. 沙盒保险箱 + 加密灾备
* **系统相册不可见**：所有离线素材仅存于应用私有沙盒中，系统相册、社交软件选图均不可见；仅在手动点击「导出至系统相册」时才写入公开目录；
* **最近任务防窥 & 全屏安全播放**：默认启用安全窗口保护（可开关），横屏播放器避让刘海与挖孔；
* **`.keelmark` 加密备份**：支持设置口令导出加密归档并跨设备恢复；隐藏保险箱（关于页连点 5 次或地址栏输入 `kezhou://vault`）支持一键红色警报彻底粉碎。

---

## <a id="free-vs-pro"></a>💎 免费配额与 VIP 权益

| 功能特性 | 免费版（开箱默认） | VIP 激活（`KB-...` 兑换码） |
| :--- | :---: | :---: |
| **浏览器门户与多站灵感采摘** | ✅ **完整开放** | ✅ **完整开放** |
| **看板 16:9 封面缓存与全屏播放器** | ✅ **完整开放** | ✅ **完整开放** |
| **`.keelmark` 口令加密导出/恢复** | ✅ **完整开放** | ✅ **完整开放** |
| **隐藏保险箱与一键粉碎** | ✅ **完整开放** | ✅ **完整开放** |
| **云端离线保存配额** | **30 天无限免费体验**（前 23 天无提示） | 🌟 **永久无限次离线保存** |

---

## <a id="download"></a>📥 下载与安装指引

> 🆕 **v2.1.0 正式发布** — 启用全新统一包名 **`com.keelmark.app`**，全渠道统一采用正式签名证书（彻底告别跨渠道签名冲突）；修复折叠屏开合导致浏览器重载的问题；更新内置 `yt-dlp 2026.12.6` 引擎；新设备默认享 **30 天无限免费体验**（前 23 天静默，剩余 ≤7 天离线缓存单行提醒）。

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
<summary><b>Q2：为什么离线保存后在系统相册里看不到视频？</b></summary>
<br/>
这是刻舟的核心隐私保护机制。离线素材隔离保存在应用私密沙盒内，防止工作参考素材混入日常相册。如需分享，可在素材卡片菜单中随时点击「导出到系统相册」。
</details>

<details>
<summary><b>Q3：如何进入隐藏的私密保险箱？</b></summary>
<br/>
前往 <b>设置 → 关于</b>，连续点击版本号区域 5 次，或在浏览地址栏输入 <code>kezhou://vault</code> 即可呼出隐藏保险箱入口。
</details>

---

## 📜 致谢与免责声明

- 解析引擎底层基于开源项目 **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** 与 Chaquopy Python 3.13 运行时构建。
- 本项目遵循 **GNU General Public License v3.0 (GPLv3)** 协议开源分发。
- **免责声明**：本软件仅供创作者用于视觉灵感学习研究、分镜拉片分析与个人合法备份，严禁用于侵犯原作者版权或未经授权的商业分发。

---

<div align="center">

**[ 🇬🇧 English ](README.md)** &nbsp;|&nbsp; **[ 🇨🇳 简体中文 ](README_zh.md)**

</div>
