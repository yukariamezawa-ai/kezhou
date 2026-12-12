<div align="center">

<img src="assets/icon.png" width="120" alt="Keelmark Icon" />

# ⛵ Keelmark (刻舟) v2.1

**Private Video Browser, Multi-Site Downloader (`yt-dlp`) & Hidden Encrypted Media Vault for Android**

<p>
  <a href="https://github.com/yukariamezawa-ai/kezhou/releases/latest">
    <img src="https://img.shields.io/github/v/release/yukariamezawa-ai/kezhou?color=0ea5e9&style=for-the-badge&logo=android" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-34d399?style=for-the-badge&logo=android" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/Package-com.keelmark.app-8b5cf6?style=for-the-badge" alt="Package ID" />
  <img src="https://img.shields.io/badge/License-GPLv3-f59e0b?style=for-the-badge" alt="GPLv3" />
</p>

**[ 🇬🇧 English ](README.md)** &nbsp;|&nbsp; **[ 🇨🇳 简体中文 ](README_zh.md)** &nbsp;|&nbsp; **[ 🌐 Landing Page ](https://yukariamezawa-ai.github.io/kezhou/)** &nbsp;|&nbsp; **[ 💎 Lifetime VIP ](https://www.patreon.com/AmezawaYukari/posts/lumen-pro-access-173920520)**

<br/>

<img src="assets/demo.gif" width="320" alt="Keelmark Interactive Workflow Demo" />

<br/>

[📥 Download APK](#-download--get-started) · [🌟 Highlights](#-what-keelmark-does) · [💎 Trial & VIP](#-free-trial-vs-vip) · [❓ FAQ](#-frequently-asked-questions)

</div>

---

## ☕ What Keelmark Is Built For

If you want to **browse privately, sniff and download videos from 1,000+ websites, and keep offline videos completely hidden from your system Gallery**, Keelmark puts everything into one lightweight Android app (**23.32 MB**).

Starting from **v2.0 / v2.1**, Keelmark runs on modular Kotlin + an embedded **Python 3.13 + `yt-dlp 2026.12.6`** extraction engine inside a **discreet, low-profile dark browser UI** — so nothing looks suspicious if someone glances at or borrows your phone, while your real offline library sits behind a hidden `.nomedia` sandbox entrance:

1. **Incognito Browser & Universal Video Sniffer**: Browse incognito by default, toggle Mobile/Desktop UA, clear cookies/cache in one tap, and capture `4K` / `1080p` / `720p` / audio streams from 1,000+ social, video, and adult websites via embedded `yt-dlp` with hotfixable parser rules.
2. **Gallery-Invisible Private Vault (`.nomedia` Sandbox)**: All saved videos and `16:9` thumbnails stay strictly inside app-private storage — invisible to Google Photos, system Gallery, WeChat, and external file pickers unless you explicitly export them.
3. **Discreet Front-End, Hidden Entrance & Anti-Peep Protection**: Low-profile dark interface up front; reveal the Hidden Vault by **tapping Version 5 times** in Settings or typing `keelmark://vault` (`kezhou://vault` also works). Includes `FLAG_SECURE` recents masking & screenshot blocking, zero-fill header **Shred**, and passphrase-encrypted `.keelmark` backup/restore.

---

## 📱 App Previews

<div align="center">
  <table>
    <tr>
      <td align="center" width="20%">
        <b>1. Discreet Incognito Browser</b><br/>
        <img src="assets/screenshots/01_explore_home.png" width="100%" alt="Discreet Incognito Browser" />
      </td>
      <td align="center" width="20%">
        <b>2. Offline Library & Covers</b><br/>
        <img src="assets/screenshots/02_inspo_board.png" width="100%" alt="Offline Library and Covers" />
      </td>
      <td align="center" width="20%">
        <b>3. Stream & Quality Picker</b><br/>
        <img src="assets/screenshots/06_ai_candidates.png" width="100%" alt="Stream and Quality Picker" />
      </td>
      <td align="center" width="20%">
        <b>4. Cutout-Safe Player</b><br/>
        <img src="assets/screenshots/05_shot_detail.png" width="100%" alt="Cutout-Safe Vault Player" />
      </td>
      <td align="center" width="20%">
        <b>5. Hidden Vault & Shred</b><br/>
        <img src="assets/screenshots/04_decoy_disguise.png" width="100%" alt="Hidden Vault and Shred" />
      </td>
    </tr>
  </table>
</div>

---

## <a id="highlights"></a>🌟 What Keelmark Does

### 🌐 1. Incognito Browser & Multi-Site Stream Sniffer
* **Incognito by Default**: Minimizes cookie and cache retention, supports Mobile/Desktop User-Agent switching, foldable screen continuity, and one-tap browsing data wipe.
* **1,000+ Site Video Extraction**: Embedded Python 3.13 + `yt-dlp 2026.12.6` detects video/audio streams on social platforms, mainstream video sites, and adult websites directly inside the browser.
* **Quality Selector & Remote Rule Hotfix**: Pick `4K`, `1080p`, `720p`, or audio-only in a dark bottom sheet, and update parser rules from Settings without waiting for a full APK release.

### 🛡️ 2. Gallery-Invisible `.nomedia` Vault & Local Player
* **Strictly Isolated Storage**: Offline downloads and cached `16:9` covers never appear in system Gallery, Photos, or social media media pickers (`VaultThumbnailCache` + `.nomedia` sandbox).
* **Import & Selective Export**: Import existing local videos from your phone into the private vault, or selectively export clips back to `Movies/Keelmark` / a chosen folder whenever needed.
* **Cutout-Safe Offline Player**: Smooth in-app ExoPlayer with playback speed control, screen rotation, and notch/cutout clearance.

### 🔐 3. Discreet Shell, Hidden Vault & Zero-Fill Shred
* **Low-Profile Front-End**: Clean dark UI keeps your private collection discreet if someone borrows your phone.
* **Hidden Entrance**: Tap **Settings → About → Version** 5 times, or enter `keelmark://vault` (or legacy `kezhou://vault`) in the address bar to open the Private Media Vault.
* **Anti-Peep & Permanent Shred**: Enable `FLAG_SECURE` (**Hide Recents Preview**) to mask the app screen in the task switcher and block screenshots; use **Shred** to zero-fill file headers and permanently delete files; export/restore passphrase-encrypted `.keelmark` backups.

---

## <a id="free-vs-pro"></a>💎 Free Trial vs. VIP

> New devices include a **30-day unlimited free trial** synced via `https://kezhou-quota-worker.yukariamezawa.workers.dev` (completely quiet for the first 23 days, with a subtle single-line reminder during offline caching in the final 7 days).

| Feature | Free Trial (30 Days Unlimited) | Lifetime VIP (`KB-...` via [Patreon](https://www.patreon.com/AmezawaYukari/posts/lumen-pro-access-173920520)) |
| :--- | :---: | :---: |
| **Incognito Browser, UA Switch & Wipe** | ✅ **Included** | ✅ **Included** |
| **Hidden `.nomedia` Vault & Cutout-Safe Player** | ✅ **Included** | ✅ **Included** |
| **Local Video Import, Shred & `.keelmark` Backup** | ✅ **Included** | ✅ **Included** |
| **Multi-Site Offline Downloads (`yt-dlp`)** | **Unlimited for 30 Days** | 🌟 **Unlimited Forever ($9.99 One-Time)** |
| **4K / High-Bitrate Stream Extraction** | Best Available in Trial | 🌟 **Unrestricted Forever** |

---

## <a id="download"></a>📥 Download & Get Started

> 🆕 **v2.1.0** — Unified package ID **`com.keelmark.app`** with one official release signature across all channels; foldable/Z Fold screen continuity fix (no browser reload on fold/unfold); updated embedded `yt-dlp 2026.12.6`; **30-day unlimited free trial** (quiet for 23 days, subtle single-line reminder at ≤7 days left).

Choose the APK tailored to your device's CPU architecture:

| Package (APK) | Architecture | `versionCode` | File Size | Direct Download |
| :--- | :--- | :---: | :---: | :--- |
| **`Keelmark-v2.1.0-arm64-v8a.apk`** | **arm64-v8a** *(Recommended)* | `201000004` | **23.32 MB** | [👉 Download](https://github.com/yukariamezawa-ai/kezhou/releases/download/v2.1.0/Keelmark-v2.1.0-arm64-v8a.apk) |
| **`Keelmark-v2.1.0-universal.apk`** | `arm64-v8a` + `x86_64` | `201000000` | **31.72 MB** | [👉 Download](https://github.com/yukariamezawa-ai/kezhou/releases/download/v2.1.0/Keelmark-v2.1.0-universal.apk) |

<details>
<summary><b>🔍 View Package SHA-256 Checksums</b></summary>

```text
FFCA8F8822E3EDD5DE9D3F5F6680CEECC38E812193770C3F493ED3B61AC62695  Keelmark-v2.1.0-arm64-v8a.apk
D8A2AA5FF1A0526D52FF58EFB24C7064D0402E5237E1E307927492D82C811BA3  Keelmark-v2.1.0-universal.apk
```
</details>

---

## <a id="faq"></a>❓ Frequently Asked Questions

<details>
<summary><b>Q1: How do I migrate from legacy <code>com.kezhou.lumen</code> (v1.9.x / v2.0.x) to v2.1.0?</b></summary>
<br/>
Starting with <b>v2.1.0</b>, Keelmark uses the unified package ID <code>com.keelmark.app</code> and a single official release signature. Export a <code>.keelmark</code> encrypted backup in the old app's Settings, install <code>v2.1.0</code> alongside it, import your backup, and uninstall the legacy app.
</details>

<details>
<summary><b>Q2: Why aren't downloaded videos visible in my phone's Gallery or Photos?</b></summary>
<br/>
That is Keelmark's core privacy sandbox design. Offline videos and thumbnails are stored inside an isolated <code>.nomedia</code> app-private directory so they never leak into your camera roll, Google Photos, or chat app media pickers. Use the Export option whenever you want to copy a clip to the system gallery.
</details>

<details>
<summary><b>Q3: How do I open the Hidden Private Vault?</b></summary>
<br/>
Tap the version badge in <b>Settings → About</b> 5 times, or type <code>keelmark://vault</code> (legacy <code>kezhou://vault</code> also works) in the browser address bar.
</details>

---

## 📜 Acknowledgments & Disclaimer

- Powered by **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** (`2026.12.6`) inside embedded Python 3.13 via Chaquopy.
- Licensed under the **GNU General Public License v3.0 (GPLv3)**.
- **Disclaimer**: Keelmark is a private browser, offline media utility, and local encrypted vault intended strictly for lawful personal backups and offline viewing. Users are solely responsible for complying with local laws, copyright rules, and website terms of service.

---

<div align="center">

**[ 🇬🇧 English ](README.md)** &nbsp;|&nbsp; **[ 🇨🇳 简体中文 ](README_zh.md)**

</div>
