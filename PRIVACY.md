# Privacy Policy — Sukun — Salah & Mindful Pause

**Last Updated:** December 2026

Sukun ("we", "our", or "the extension") is built on a strict privacy-first, offline-first architecture.

## 1. Data Collection & Transmission
- **Zero Personal Data Collected:** Sukun does not collect, store, transmit, sell, or share any personal information, browsing history, IP addresses, or usage analytics.
- **100% Offline Operation:** All astronomical prayer-time calculations, Quranic verses, and Hadith reflections are bundled locally inside the extension package. Sukun makes **zero** external network requests.

## 2. Local Storage
All user preferences and local consistency metrics are stored strictly on your device using Chrome's `chrome.storage.local` API:
- Selected mode (Salah Mode or Mindful Pause Mode)
- Selected city or custom latitude/longitude coordinates
- Calculation method and Asr juristic school
- Distraction blocklist domains and quiet window schedules
- Local honored-window count and daily streak counter

You can clear all stored data at any time by uninstalling the extension or clearing extension storage in Chrome.

## 3. Permissions Usage
- **`storage`:** Saves your preferences, blocklist, and streak counter locally on your device.
- **`alarms`:** Schedules pre-prayer warnings, pause windows, and periodic focus breaks reliably in the background.
- **`tabs` & `activeTab`:** Checks whether an open tab matches your configured distraction domain list and lets you test the pause overlay on your active tab. Tab URLs are checked strictly in memory and are never logged or transmitted.
- **`offscreen`:** Used solely with `AUDIO_PLAYBACK` to play the locally bundled 32-second Adhan audio when a scheduled Salah time arrives.
- **Website Access (`http://*/*`, `https://*/*`):** Required solely to display the non-destructive pause overlay and pre-prayer reminder banner on websites during active pause windows.
