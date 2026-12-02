# SM-S908U Update Guide — One UI 5.1 → One UI 8 (Android 16)

Manual update guides for the **Samsung Galaxy S22 Ultra (SM-S908U, US model)** that is stuck on One UI 5.1 / Android 13 (security patch ~July 2023) while Settings → Software update says "up to date".

Official firmware only — no root, no warranty/Knox issues.

**Live site:** see the repository's GitHub Pages URL (https://unifyweb3.github.io/s908u-update-guide/)

## Why is the phone stuck?

US "U" carrier models receive OTA updates through the US carrier / Samsung US channel. Imported phones, phones used outside the US, or phones on a different carrier than they were sold for match no update channel — so the phone reports "up to date" while Samsung has shipped Android 16 / One UI 8 for it. Flashing official firmware manually bypasses that channel.

## Files

| File | What it is |
|------|------------|
| `index.html` | Landing page linking both guides (GitHub Pages root) |
| `s908u-odin-flash-guide.html` | Windows guide — full Odin flash, step by step |
| `s908u-odin-flash-guide.md` | Same Windows guide, Markdown |
| `s908u-mac-update-guide.html` | macOS guide — Smart Switch for Mac, service center, borrowed Windows PC, Heimdall/VM |
| `s908u-mac-update-guide.md` | Same macOS guide, Markdown |

## Key facts

- **Model:** SM-S908U only. Not SM-S908U1 / SM-S908B / SM-S908E.
- **Firmware:** `S908USQSAGZH3` (Android 16, August 2026 security patch) or newer — CSC build `S908UOYNAGZH3` (OYN multi-CSC for USA). USC/ATT/VZW/TMB packages all ship the same OYN CSC.
- **Bootloader:** binary goes 3 → A (10). No downgrade path.
- **HOME_CSC** keeps data; **CSC** wipes. Re-Partition must never be ticked.
- Flashing does **not** SIM-unlock a carrier-locked phone.

## Safety

Back up first (Smart Switch). Confirm the phone is **SM-S908U** and **Settings → About phone → Status → Phone status = Official** before flashing anything. Follow the guides at your own risk; official Samsung firmware used throughout.

Firmware source: [SamFW — SM-S908U](https://samfw.com/firmware/SM-S908U) · [SamMobile](https://www.sammobile.com/samsung/galaxy-s22-ultra/firmware) · Frija (model `SM-S908U`, CSC `OYN`).
Build history per CSC with bootloader bit and patch level (reference, no downloads): [FirmwareIndex — SM-S908U](https://firmwareindex.com/samsung/sm-s908u/).
