# Personal Drape Studio & 16-Season Palette Passport (v2 — Multi-Profile & Air-Gapped Offline Edition)

A 100% local, zero-server, **zero-CDN** browser studio reverse-engineered from **The Color Countess (Megan Bentley)** and the **International Image Institute 16-Palette Munsell Flow System**.

## Air-Gapped Desktop & Mobile Usage
- **Desktop (Zero Server):** Double-click `index.html` in Chrome, Edge, or Safari. Every CSS utility class (all 205 rules) and all 640 Munsell swatches are compiled inline — zero internet connection required.
- **Phone / Samsung Galaxy Z Fold 7:**
  - Copy `index.html` directly to your phone (via Windows Phone Link, USB, Google Drive offline, or email) and open in Chrome/Samsung Internet — works in Airplane Mode.
  - Or serve the folder on your LAN (`python -m http.server 8090`) once and tap **"Add to Home Screen"** — `manifest.json` and `sw.js` cache the entire studio for offline native-app launch.

## Multi-Person Profiles & Duo Harmony Matcher
- **IndexedDB Multi-Profile Slots:** Pre-seeded with **Matt** and **Wander** slots, plus unlimited `+ New`, `Rename`, and `Delete` profile actions right in the top bar.
- **Full State Isolation:** Switching profiles preserves each person's full source photo, white-balance RGB gains, oval face mask, hair stop-sign gate, 4-round tournament votes, locked Iconic Season, and favorited `♥` swatches without overwriting `localStorage`.
- **PC ↔ Phone Sync:** Use **Export Profiles (.json)** and **Import (.json)** in the header to move all saved profiles and cutouts between your PC and mobile phone.
- **Duo & Household Palette Harmony Matcher (Tab 4):** Compares any two saved profiles side-by-side and automatically computes their top perceptual bridge colors for coordinated event outfits, portraits, and shared spaces.
