# Warframe Trader

A desktop trading companion for Warframe. Windows, free, and everything runs on your own PC.

**[Download the latest release](../../releases/latest)**

This repository hosts the downloads only — there is no source here.

---

## What it does

- **Screenshot scanning** — screenshot your inventory, relics, mods or rivens in game and it reads
  them with on-device OCR. No cloud, no uploads.
- **Price checks** against warframe.market, with a background sync for the items you own.
- **Trade log** read from the game's own `EE.log`, so completed trades record themselves.
- **Riven grading** — roll quality, what a riven is worth, what to reroll.
- **Baro kiosk**, mastery tracking, arsenal builds, platinum sales history.

## Optional: the Vault Advisor

If you use [AlecaFrame](https://alecaframe.com) — the free Overwolf overlay — one extra tab reads the
local snapshot it keeps of your account and ranks the whole thing: what to sell, what to melt for
ducats, which relics to crack or refine, which parts to buy to finish a set, what to farm next.

It is entirely optional, and every other tab works without it. The snapshot is read **read-only** and
decrypted on your machine; nothing about your account leaves it.

## Installing

Download ****Warframe.Trader.Setup.<version>.exe**** and run it — per-user, no admin needed. There is also
a portable `.exe` if you would rather not install anything.

Windows will show a blue **"Windows protected your PC"** box, because these builds are not
code-signed. Click **More info → Run anyway**. Verify the download against `SHA256SUMS.txt` if you
would like to be sure:

```powershell
Get-FileHash "Warframe.Trader.Setup.1.5.0.exe" -Algorithm SHA256
```

## Privacy

- **No account login.** It never asks for your Warframe credentials — and you should never give them
  to any third-party tool.
- Network use is limited to warframe.market price data, the relics.run price roll-up, and item
  artwork. No telemetry, no analytics.
- Every install starts empty. Builds are scanned at package time for any trace of the developer's own
  folders or data.

## Requirements

Windows 10 or 11, 64-bit.

---

Not affiliated with Digital Extremes. Warframe is a trademark of Digital Extremes Ltd.
