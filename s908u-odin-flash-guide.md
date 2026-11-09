# Samsung Galaxy S22 Ultra (SM-S908U)
## Manual Update Guide: One UI 5.1 → One UI 8 (Android 16)

**Who this guide is for**

- **SM-S908U** only — Galaxy S22 Ultra, US model. Not SM-S908U1, not SM-S908B, not SM-S908E.
- Stuck on One UI 5.1 / Android 13, security patch around July 2023.
- Settings → Software update says "up to date" even though newer updates exist.
- Settings → About phone → Status → Phone status says **Official**.
- You want to update the phone manually with Odin on a Windows PC.

> If your model number is not **SM-S908U**, or your phone status says **Custom / modified / rooted**, stop. This guide is not for you.

---

## Why this is necessary

- The **SM-S908U** is a US carrier model. US models get their OTA (over-the-air) updates through the US carrier / Samsung US channel, not directly from Samsung's global server.
- If the phone is used outside the US, or on a carrier it was not sold for, or has no US carrier SIM, that channel has no update path for it. The phone then says "up to date" forever, even though Samsung released Android 16 / One UI 8 for it.
- SIM-unlocking the phone does not change this.
- Flashing official firmware manually is the fix.
- You can jump straight from 5.1 to 8. You do **not** need to install any updates in between.

---

## What you need (check all before starting)

- Windows PC (not Mac)
- Odin3 v3.14.4 (if yours is older, get 3.14.4). Use normal Odin — not a patched/modded one
- Samsung USB Driver for Mobile Phones
- A good USB-C data cable (original Samsung cable is best; not a charge-only cable)
- At least 20 GB free on the PC
- Phone battery at 50% minimum (70%+ is better)
- A backup of your data (Smart Switch to PC, or Cloud backup)
- Your Google and Samsung account passwords
- About 1 hour — mostly waiting for a ~9.5 GB download and the first boot

---

## Quick facts to accept before starting

- Flashing does **not** SIM-unlock a carrier-locked phone. It only updates the software.
- Official firmware does **not** trip Knox and does **not** void warranty.
- The bootloader goes from binary 3 to binary A (10). After this you **cannot downgrade** back to 5.1. That is normal and expected.
- Flashing **can wipe your data** if you choose the wrong CSC file. Use **HOME_CSC** to keep data (explained below).
- Do **not** enable OEM unlock. You do not need it. US models are bootloader-locked.
- One UI 8 / Android 16 is newer than One UI 7.1. That is the correct target.

---

## Part 1 — Download the firmware (start here)

1. Go to `samfw.com/firmware/SM-S908U`
2. Choose carrier **USC**, **ATT**, **VZW** or **TMB** — it does not matter much, because all of them contain the same CSC build. Build to use:
   - PDA / system: `S908USQSAGZH3` (or newer)
   - CSC: `S908UOYNAGZH3` (this is OYN, the USA multi-CSC — the same CSC your phone already has)
   - Android 16, One UI 8, security patch August 2026, size about 9.5 GB
3. Direct link example: `samfw.com/firmware/SM-S908U/USC/S908USQSAGZH3`
4. Note: **"OYN" is not a separate download region.** It is the multi-CSC inside all US carrier packages. That is why you cannot find it on its own. Pick USC (or your carrier) and the CSC inside will be OYN.
5. Alternatives if SamFW is slow:
   - `sammobile.com/samsung/galaxy-s22-ultra/firmware`
   - Frija tool — enter model `SM-S908U`, CSC `OYN`, Check Update, then Download. Often faster.
6. Check the downloaded ZIP **before extracting**:
   - Filename contains `sm-s908u` and `s908usqsagzh3` (or a newer build)
   - CSC build is `S908UOYNAGZH3` (or newer, same family)
   - Size about 9.5 GB
7. If it is a different model or an older build, delete it and download again. Do not flash it.
8. If the download fails or is corrupted, delete and re-download. Do not try to flash a broken file.

---

## Part 2 — Install the driver and prepare Odin

1. Install **Samsung USB Driver for Mobile Phones** (from Samsung's developer site). If Smart Switch is already installed on the PC, the driver is probably already there.
2. Restart the PC if the installer asks.
3. Extract the Odin ZIP to a folder (do not run Odin from inside the ZIP).
4. Right-click `Odin3 v3.14.4.exe` → **Run as administrator**.
5. In Odin, leave everything at default. **Auto Reboot** and **F. Reset Time** should be ticked.
6. Do **not** tick **Re-Partition** (the box must stay empty). Do **not** tick **Nand Erase**. Do not touch any other checkbox.
7. If Windows Defender flags Odin, allow it. It is a common false positive.

---

## Part 3 — Extract the firmware

1. Right-click the downloaded ZIP → **Extract All**. If Windows fails, use 7-Zip.
2. Open the extracted folder. You should see five files ending in `.tar.md5`:

   | File | What it is |
   |------|------------|
   | `BL_...tar.md5` | Bootloader |
   | `AP_...tar.md5` | System (this is the big one) |
   | `CP_...tar.md5` | Modem / phone |
   | `CSC_...tar.md5` | Region/carrier settings — **wipes the phone** |
   | `HOME_CSC_...tar.md5` | Region/carrier settings — **keeps your data** |

3. Do not rename them. Do not extract these `.tar.md5` files any further.
4. If you only see one big file, extract that too until all five appear.

---

## Part 4 — Boot the phone into Download Mode

1. Unplug the phone from the PC.
2. Power the phone off completely.
3. Press and hold **Volume Up + Volume Down** together.
4. While holding both, plug the USB cable into the phone. Keep holding.
5. A warning screen appears. Press **Volume Up** once to continue.
6. You will see a blue/green screen with **"downloading..."** and a small Android logo. That is Download Mode. Do not press anything else on the phone.
7. You do not need Developer Options, USB debugging, or OEM unlock for this.

---

## Part 5 — Connect Odin

1. Odin should now show a blue box under **ID:COM** with a COM number. That means it sees the phone.
2. If the box is empty:
   - Unplug the phone
   - Try another USB port (a rear port, preferably USB 2.0)
   - Try a different / original cable
   - Reinstall the Samsung USB driver
   - Close Smart Switch on the PC
   - Reopen Odin as administrator
3. Do not continue until you see the COM port. Flashing without it will not work.

---

## Part 6 — Load the firmware files

1. Click **BL** → select the `BL_...tar.md5` file.
2. Click **AP** → select the `AP_...tar.md5` file. This is the big one. Odin may appear frozen for 30–60 seconds while it loads. Wait for it.
3. Click **CP** → select the `CP_...tar.md5` file.
4. Click **CSC** → select `HOME_CSC_...tar.md5` to keep your data, or `CSC_...tar.md5` to wipe the phone. **Do not load both. Do not load neither.**
   - For your first flash, use **HOME_CSC**. It is the safe choice and keeps your data.
   - If the phone acts weird afterwards (constant crashes, battery drain, network issues), you can factory reset later, or reflash with `CSC_...tar.md5` for a clean install.
5. Wait until all four slots show as loaded before continuing.

---

## Part 7 — Flash

1. Double-check before you click anything:
   - Model is **SM-S908U**
   - CSC build is **S908UOYNAGZH3** (or newer)
   - BL, AP, CP, and CSC are all loaded
   - **Re-Partition is NOT ticked**
2. Click **Start**.
3. Do not unplug the cable. Do not touch the phone. Do not close Odin. Do not open any other program.
4. The phone screen and Odin both show progress. This takes about 10–15 minutes.
5. When it is done, Odin shows **"PASS!"** in green and the phone reboots by itself.
6. If Odin shows **"FAIL"**, stop. Do not keep clicking Start blindly. Read the Troubleshooting section below.

---

## Part 8 — First boot and verification

1. The phone will show the Samsung logo for a long time (up to 10–20 minutes). This is normal after a 3-year jump. Do not force restart unless it is stuck for more than 30 minutes.
2. Unlock the phone. If you used HOME_CSC, your apps and data should be there.
3. Check **Settings → About phone → Software information**:
   - Android version: **16**
   - One UI version: **8**
   - Build number should contain `S908USQSAGZH3` (or newer)
4. Check **Settings → About phone → Status → Security patch level** — should be August 2026 (or newer).
5. Check **Settings → Software update → Download and install** — it should now be up to date.

---

## Troubleshooting

**Odin does not see the phone**

Cable, port or driver. Rear USB 2.0 port, original cable, reinstall the driver, close Smart Switch, reopen Odin as admin.

**Odin says "FAIL" or "Complete(Write) operation failed"**

Do not panic. Unplug the phone, re-enter Download Mode, and try again with a different cable/port. If it fails at the same point, the firmware ZIP is probably corrupted — delete it and re-download from another mirror (SamMobile / SamFrew / Frija).

**Phone stuck on Samsung logo for more than 30 minutes**

Hold **Power + Volume Down** for 10 seconds to force reboot. If it still will not boot, factory reset from recovery, or reflash with the `CSC_...tar.md5` file (this wipes the phone).

**"Only official released binaries are allowed"**

Wrong firmware, or the phone is not Official. Re-check the model and CSC. Do not flash modified/patched firmware.

**Phone gets hot or feels slow**

Normal during flash and first boot. Keep it on a hard surface, not a bed, and just wait.

**After flash, apps crash or battery drains fast**

Do a factory reset (Settings → General management → Reset → Factory data reset). If that does not fix it, reflash with `CSC_...tar.md5` for a fully clean install.

---

## Frequently Asked Questions

**Q: Will this wipe my data?**
A: Not if you use `HOME_CSC_...tar.md5`. Yes if you use `CSC_...tar.md5`. With HOME_CSC your data and PIN stay, but after a 3-year jump a few apps may misbehave; a factory reset usually fixes that.

**Q: Will this SIM-unlock my carrier-locked phone?**
A: No. Flashing official firmware never changes the lock status. The phone stays locked to its original carrier if it was locked.

**Q: Does this void warranty or trip Knox?**
A: No. Official Samsung firmware keeps Knox intact. Only modified/custom ROMs trip Knox.

**Q: Can I use SM-S908U1 / SM-S908B / SM-S908E firmware instead?**
A: No. Only **SM-S908U** firmware. Flashing a different model's firmware can brick the phone.

**Q: Which carrier package should I choose — USC, ATT, VZW or TMB?**
A: They are the same firmware with the same CSC (OYN). Choose the one that matches your SIM/carrier if you can; otherwise USC or any of the others works. The carrier label only changes the default branding, not the system.

**Q: Why did Samsung stop pushing updates?**
A: It didn't "stop" — US carrier models use the US update channel, which does not match phones imported, used abroad, or on a carrier they were not sold with. The updates exist; they just are not delivered over the air. That is why we flash manually.

**Q: Can I go back to 5.1 after this?**
A: No. The bootloader upgrades from binary 3 to binary A. There is no downgrade path.

**Q: Do I need the latest build, or can I use the January 2026 build?**
A: Use the latest one you can (`S908USQSAGZH3`, August 2026 patch). Flashing the latest is always the right move.

**Q: What if the download is slow?**
A: The file is ~9.5 GB. A slow connection may need most of your hour. Do not rush the flash; a half-downloaded or corrupted ZIP causes "FAIL". Better to wait than flash a bad file.

**Q: Will OTA updates work after the flash?**
A: Maybe. If your CSC/SIM now matches the update channel, OTA will work again. If not, you will need to repeat this manual flash for each new release. Either is fine.

**Q: If I used `CSC_...tar.md5` (wipe), what do I need afterwards?**
A: The Google account that was on the phone (FRP check), your Samsung account password, eSIM may be removed — have your carrier details ready to re-add it, and re-add Samsung Pay / Wallet cards.

**Q: Something in this guide doesn't match my phone.**
A: Stop. Your phone may be a different model, region, or rooted/modified — none of which this guide covers. Send a photo of Settings → About phone before doing anything.

---

## Final checklist before you press "Start"

- [ ] Model number is **SM-S908U**
- [ ] Phone status is **Official**
- [ ] Backup done
- [ ] Battery 50%+
- [ ] Original / good USB-C cable, rear USB port
- [ ] Odin 3.14.4, ran as administrator
- [ ] BL, AP, CP loaded; CSC = **HOME_CSC** chosen
- [ ] **Re-Partition** unticked
- [ ] You are prepared not to unplug until **"PASS!"**
