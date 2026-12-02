# Wplace Ita Studio

![version](https://img.shields.io/badge/version-2.7.1.155-2d1bb0) ![Chrome](https://img.shields.io/badge/Chrome%20%2F%20Brave-109%2B-4285f4) ![Tampermonkey](https://img.shields.io/badge/Tampermonkey-userscript-00485b) ![languages](https://img.shields.io/badge/languages-IT%20%C2%B7%20EN%20%C2%B7%20RU%20%C2%B7%20ZH-9b59b6)

**Overlay, auto-painting tools, a Wplace palette converter and "charges are full" alerts for [Wplace](https://wplace.live).**
Available as a **Chrome / Brave extension** and as a **Tampermonkey userscript**.

🇮🇹 [Leggi in italiano](README.it.md)

<p align="center">
  <img src="popup-en.png" alt="Wplace Ita Studio popup" width="320">
</p>

> **Unofficial project.** Not affiliated with Wplace. Automating actions on a website may go against its rules: use it at your own risk.

---

## ✨ Features

- 🖼️ **Image overlay** – place a template on the map and see exactly which pixels are still missing.
- 🤖 **Auto mode** – automatic painting with adjustable click delay, placement mode and order, per-series limit, random extra delay, "ignore wrong color", dark map and more.
- 🎨 **Wplace palette converter** – convert any picture to the Wplace palette (free + premium colors) when you load it. Choose the resize method (nearest, bilinear, Lanczos), dithering (none, Floyd–Steinberg, Bayer) and the alpha threshold, and see how many pixels of each color you will need.
- ⚡ **Charges counter** – how long until your charges are full, and at what time.
- 🔎 **Fixed zoom and move tools** – a fixed 16.67 zoom button and arrow buttons to nudge the view.
- 🕘 **History** – reload previous images, with a delete button for each entry.
- 🖼️ **Community gallery** – browse and publish artworks.
- 🌍 **4 languages** – Italian, English, Russian and Chinese.

## 🧩 Extension extras

The browser extension adds a popup (click the **W** icon):

| | |
|---|---|
| 🔔 **Bell** | Turn on the *"ready to paint"* alert. When your charges are full you get a notification **with a short chime**, even if the Wplace tab is closed or you are on another site (the browser has to stay open). Off by default. |
| ⏳ **Full recharge / Full at** | Time left and the exact time your charges will be full. |
| 🎯 **Pixels** | Your current charges and your maximum, updated in real time. |
| ℹ️ **Info** | A short explanation of how the popup works. |
| 🌍 **Language** | The popup and the notification follow the language chosen in the script settings and switch as soon as you change it. |

The popup uses the same colors as the in-page theme.

---

## 📥 Installation

### Option A – Chrome / Brave extension (recommended)

1. Download `wplace-ita-studio-extension-vX.X.X.X.zip` from the [Releases](../../releases) page.
2. Open `chrome://extensions` (Chrome) or `brave://extensions` (Brave).
3. Turn on **Developer mode** (top right).
4. **Drag the file** onto the page (or unzip it and use **Load unpacked**).
5. Open [wplace.live](https://wplace.live) and reload with `Ctrl+Shift+R`.

Requires Chrome / Brave **109 or newer**.

**Updating:** remove the old version first, then install the new one. After updating, reload Wplace once so the popup can read the language and charges again.

### Option B – Tampermonkey userscript

1. Install [Tampermonkey](https://www.tampermonkey.net/).
2. Create a new script and paste the contents of `wplace-ita-studio-vX.X.X.X.js` (or open the raw file and let Tampermonkey install it).
3. Open [wplace.live](https://wplace.live).

> The popup, the bell, the sound and the popup languages are **extension** features. The userscript has the overlay, the converter and the auto mode.

> ⚠️ **Don't run the extension and the userscript at the same time**: the tool would start twice.

---

## 🔐 Extension permissions explained

| Permission | Why it is needed |
|---|---|
| `storage` | Remember whether the alert is on, the language and your latest charges data. Stored locally in your browser. |
| `alarms` | Schedule the "charges are full" alert for the right moment. |
| `notifications` | Show the alert. |
| `offscreen` | Play the short chime (a service worker cannot play audio by itself). |
| Hosts: `wplace.live` | Run on Wplace and bring the tab to the front when you click the notification. |
| Hosts: `catbox.moe`, `uguu.se`, `qu.ax` | Image hosting used by the gallery. |
| Hosts: `discord.com`, `discordapp.com`, `discordapp.net` | Gallery and Discord features. |
| Hosts: `youtube.com`, `youtu.be`, `tiktok.com`, `soundcloud.com`, `spotify.com`, `spotify.link` | Media links. |
| Hosts: `clck.ru`, `sba.yandex.ru` | Link helpers. |

Network requests to these hosts are made by the extension's background worker, and only on behalf of pages from `wplace.live`.

---

## 🛠️ Customizing the texts

All popup and notification texts live in a single file, `i18n.js`, for Italian, English, Russian and Chinese. Edit a line there and reload the extension.

## 📝 Changelog (latest)

**2.7.1.155**
- Popup colors now match the in-page theme.

**2.7.1.154**
- Popup and notification follow the language chosen in the script settings (IT, EN, RU, ZH).

**2.7.1.153**
- "Charges are full" alert now plays a short chime, even with the Wplace tab closed.

**2.7.1.152**
- New popup layout: bell, info button, full recharge / full at, Pixels (current / max).

**2.7.1.147**
- Auto mode no longer mistakes the purple-blue palette colors (Slate Blue, Indigo, Dark Indigo, Blue, Light Indigo, Dark Blue) for pixels still to paint, so it stops painting over finished pixels.

**2.7.1.146**
- Auto mode remembers where it has already clicked and does not click there again in the same pass.

## 🙏 Credits

Based on the open-source project [wplace_helper](https://github.com/MidTano/wplace_helper) by **MidTano**. Modified and extended by **AndritGames69**.

## 📄 License

See the [LICENSE](LICENSE) file.
