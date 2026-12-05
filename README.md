<div align="center">

<img src="assets/icon.png" width="120" alt="Keelmark Icon" />

# ⛵ Keelmark (刻舟) v2.0

**Aesthetic AI Video Inspiration Browser, Smart Prompt Board & Private Sandboxed Vault for Creators**

<p>
  <a href="https://github.com/yukariamezawa-ai/kezhou/releases/latest">
    <img src="https://img.shields.io/github/v/release/yukariamezawa-ai/kezhou?color=0ea5e9&style=for-the-badge&logo=android" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-34d399?style=for-the-badge&logo=android" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/Package-com.kezhou.lumen-8b5cf6?style=for-the-badge" alt="Package ID" />
  <img src="https://img.shields.io/badge/License-GPLv3-f59e0b?style=for-the-badge" alt="GPLv3" />
</p>

**[ 🇬🇧 English ](README.md)** &nbsp;|&nbsp; **[ 🇨🇳 简体中文 ](README_zh.md)** &nbsp;|&nbsp; **[ 🌐 Landing Page ](https://yukariamezawa-ai.github.io/kezhou/)**

<br/>

<img src="assets/demo.gif" width="320" alt="Keelmark 2.0 Interactive Workflow Demo" />

<br/>

[📥 Download APK](#-download--get-started) · [🌟 Highlights](#-what-keelmark-20-does) · [💎 Quota & VIP](#-free-tier-vs-vip) · [❓ FAQ](#-frequently-asked-questions)

</div>

---

## ☕ What Changed in Keelmark 2.0 (Formerly Lumen Browser)

Creators exploring Runway, Kling AI, Sora, Bilibili, or YouTube need one workspace to **browse cleanly, inspect multi-source video streams, curate visual inspiration boards with real cover previews, and isolate offline media inside a private sandbox**.

In **v2.0.0**, we evolved *Lumen Browser* into **Keelmark (刻舟 2.0)** with a modular Kotlin + embedded Python 3.13 (`yt-dlp`) engine—preserving the `com.kezhou.lumen` package name for effortless in-place upgrades while shrinking the `arm64-v8a` APK by **65%** (from 67.1 MB down to **23.31 MB**):

1. **Prism Noir 2.0 Experience**: Rebuilt glassmorphism UI with clean single-page portal cards, omnibar navigation, and unified dark BottomSheet dialogs.
2. **Real-Time Multi-Candidate Extraction**: Embedded Python 3.13 + `yt-dlp` engine supports hotfixable rule packs (`v1/hotfix`) and picks `1080P` / `720P` / audio streams directly inside the browser sheet.
3. **Inspo Board & Sandboxed Private Vault**: Persistent `16:9` local cover thumbnails (`VaultThumbnailCache`), AI tag generation / structuring, encrypted `.keelmark` backup export with passphrase strength meter, cutout-safe landscape Vault Player, and a 5-tap secret vault entrance with instant shred protection.

---

## 📱 App Previews (v2.0.0)

<div align="center">
  <table>
    <tr>
      <td align="center" width="20%">
        <b>1. AI Portal & Omnibar</b><br/>
        <img src="assets/screenshots/01_explore_home.png" width="100%" alt="AI Portal Home" />
      </td>
      <td align="center" width="20%">
        <b>2. Inspo Board & Covers</b><br/>
        <img src="assets/screenshots/02_inspo_board.png" width="100%" alt="Inspo Board" />
      </td>
      <td align="center" width="20%">
        <b>3. Smart Media Picker</b><br/>
        <img src="assets/screenshots/06_ai_candidates.png" width="100%" alt="Smart Candidate Picker" />
      </td>
      <td align="center" width="20%">
        <b>4. Cutout-Safe Player</b><br/>
        <img src="assets/screenshots/05_shot_detail.png" width="100%" alt="Vault Player" />
      </td>
      <td align="center" width="20%">
        <b>5. Private Vault & Shred</b><br/>
        <img src="assets/screenshots/04_decoy_disguise.png" width="100%" alt="Private Vault" />
      </td>
    </tr>
  </table>
</div>

---

## <a id="highlights"></a>🌟 What Keelmark 2.0 Does

### 🎬 1. AI Hub Browser & Floating Capture Capsule
* **Curated Portal Grid**: Quick launch cards for Kling AI, Dreamina (即梦), Bilibili, YouTube, Xinpianchang (场库), and Runway Watch;
* **Multi-Source Candidate Sheet**: Inspect extracted qualities, durations, and thumbnails inside a sleek dark modal before queuing;
* **Inspo Board & AI Tagging**: Organize collected references with local 16:9 cover previews and custom OpenAI-compatible AI structuring.

### ⚡ 2. Embedded Chaquopy Engine + Hotfixable Rules
* **Ultra-Compact Footprint**: `Keelmark-v2.0.0-arm64-v8a.apk` weighs just **23.31 MB** with bundled Python 3.13 + `yt-dlp`;
* **Remote Rule Hotfix**: Update extraction rules in-app from the About card without waiting for a full APK release;
* **Cloud Quota Sync**: Connects to `https://kezhou-quota-worker.yukariamezawa.workers.dev` by default with a **30-day unlimited free trial** out of the box (quiet for the first 23 days, subtle single-line reminder during offline caching in the final 7 days) and instant `KB-...` lifetime activation.

### 🛡️ 3. Sandboxed Vault & Encrypted Backup
* **Invisible to System Gallery**: Saved media lives strictly inside app-private storage (never leaked to Photos, WeChat, or gallery scanners unless explicitly exported);
* **Cutout-Safe Fullscreen Player & Recents Privacy**: Smooth edge-to-edge playback with notch clearance and `FLAG_SECURE` screen-capture protection option;
* **Encrypted `.keelmark` Archive**: Export and restore your entire collection & metadata with passphrase encryption, plus one-tap red-alert shredding inside the 5-tap Vault.

---

## <a id="free-vs-pro"></a>💎 Free Tier vs. VIP

| Feature | Free Tier (Default) | VIP License (`KB-...`) |
| :--- | :---: | :---: |
| **AI Portal, Omnibar & Board Curation** | ✅ **Included** | ✅ **Included** |
| **Real 16:9 Cover Thumbnails & Player** | ✅ **Included** | ✅ **Included** |
| **Encrypted `.keelmark` Vault Backup** | ✅ **Included** | ✅ **Included** |
| **Offline Media Saves** | **30-Day Unlimited Free Trial** (Synced via Quota Worker) | 🌟 **Unlimited Forever** |
| **4K / High-Bitrate Extraction** | Best Available in Quota | 🌟 **Unrestricted** |

---

## <a id="download"></a>📥 Download & Get Started

> 🆕 **v2.0.1** — Upgraded to a **30-day unlimited free trial** synced with the live Cloudflare Quota Worker (quiet during days 30→8, with a single-line reminder during offline caching starting at ≤7 days left); cleaner quiet status display in Settings; keeps `com.kezhou.lumen` seamless upgrade compatibility.

Choose the APK tailored to your device's CPU architecture:

| Package (APK) | Architecture | `versionCode` | File Size | Direct Download |
| :--- | :--- | :---: | :---: | :--- |
| **`Keelmark-v2.0.1-arm64-v8a.apk`** | **arm64-v8a** *(Recommended)* | `200010004` | **23.31 MB** | [👉 Download](https://github.com/yukariamezawa-ai/kezhou/releases/download/v2.0.1/Keelmark-v2.0.1-arm64-v8a.apk) |
| **`Keelmark-v2.0.1-universal.apk`** | `arm64-v8a` + `x86_64` | `200010000` | **31.71 MB** | [👉 Download](https://github.com/yukariamezawa-ai/kezhou/releases/download/v2.0.1/Keelmark-v2.0.1-universal.apk) |

<details>
<summary><b>🔍 View Package SHA-256 Checksums</b></summary>

```text
8411A45109556F20A75AE56F5860BE52D0AC2131B0808F13F9AB09DF8714F9D0  Keelmark-v2.0.1-arm64-v8a.apk
5F0A30ACF2014D2F497DCACE1442C57F6ED143D89CB1CC701C7F5FF42A814D12  Keelmark-v2.0.1-universal.apk
```
</details>

---

## <a id="faq"></a>❓ Frequently Asked Questions

<details>
<summary><b>Q1: Can I upgrade directly from Lumen Browser v1.9.5 or Keelmark v2.0.0 to v2.0.1?</b></summary>
<br/>
Yes! Keelmark v2.0.1 retains the <code>com.kezhou.lumen</code> application ID and is signed with the same release certificate on GitHub (higher <code>versionCode</code>: <code>200010004</code> / <code>200010000</code>), so installing it upgrades seamlessly in-place.
</details>

<details>
<summary><b>Q2: Why aren't offline saved clips visible in the system gallery?</b></summary>
<br/>
That is Keelmark's privacy-first design. Offline files live inside an isolated app sandbox so private research clips and references never mix with your camera roll. Use the card menu's Export action whenever you want to publish a clip to the system gallery.
</details>

<details>
<summary><b>Q3: How do I access the Private Vault?</b></summary>
<br/>
Tap the version badge in <b>Settings → About</b> 5 times (or type <code>kezhou://vault</code> in the omnibar) to reveal the Private Vault workspace.
</details>

---

## 📜 Acknowledgments & Disclaimer

- Powered by **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** inside embedded Python 3.13 via Chaquopy.
- Licensed under the **GNU General Public License v3.0 (GPLv3)**.
- **Disclaimer**: Designed strictly for local creator reference archiving, study, and personal media curation. Respect original creators' rights and applicable terms.

---

<div align="center">

**[ 🇬🇧 English ](README.md)** &nbsp;|&nbsp; **[ 🇨🇳 简体中文 ](README_zh.md)**

</div>
