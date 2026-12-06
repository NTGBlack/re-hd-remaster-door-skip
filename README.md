# RE HD Remaster Door Skip — skip or speed up the door scenes in Resident Evil HD Remaster

![RE HD Remaster Door Skip](assets/rehd-door-skip-header.jpg)

**For Resident Evil / biohazard HD REMASTER (Steam, bhd.exe 1.1.0) · Windows · single-player · beta · free mod, not for sale**

Press **Alt+D** and pick how the door-opening scenes between rooms play:

- **Normal** — the game's own door scene, untouched
- **x2 · x4 · x8 · x16** — the door scene is still shown, just faster
- **Skip** — after the room fades out the screen simply stays **black**, and the next room fades in **as soon as it is loaded**: about **2 s per door instead of 7.5 s**

Works for doors, stairs and ladders, as Jill and Chris.

The door scene used to hide the loading of the next room, so the mod never cuts the loading short: if the room is not loaded yet, the game waits for it and shows **"Area still loading…"** in the middle of the screen (only when the wait is longer than 0.3 s). Loading itself always runs at normal speed.

![Before / after: at the door → black for a moment → next room](assets/rehd-door-skip-gallery.jpg)

## ⬇️ Download

**[Latest release](https://github.com/NTGBlack/re-hd-remaster-door-skip/releases/latest)** or **[Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/282)**: `RE_HD_Remaster_Door_Skip_<version>.zip`. Check the SHA-256 in the release notes.

## Install

1. Back up your save (`Steam\userdata\<id>\304240\remote`).
2. Steam → right-click the game → **Manage → Browse local files**.
3. Copy `msvfw32.dll` from the archive into that folder — the same folder as `bhd.exe` (the game's .exe).
4. Start the game. That's it.

Uninstall: delete `msvfw32.dll` (and the `NTGBlack` folder if you want).

## Use

| Key | |
|---|---|
| **Alt+D** | Opens the small **Door speed** window: Normal / x2 / x4 / x8 / x16 / Skip. Press Alt+D again for the next speed, or click one with the mouse. Saved at once and remembered; the window closes by itself after 4 s. |

- Settings: `NTGBlack\DoorSkip.ini` (`Mode=normal | x2 | x4 | x8 | x16 | skip`; from 1.0.0, ON becomes Skip and OFF becomes Normal)
- Log: `NTGBlack\DoorSkip_log.txt` (one line per door — attach it to bug reports)

## ➕ Also try (works together with Door Skip)

| Mod | What it does | Links |
|---|---|---|
| **RE HD Remaster Cheat Menu** (`dinput8.dll`) | In-game cheat menu (Alt+O), controller support, 5 languages | [Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/276) · [GitHub](https://github.com/NTGBlack/re-hd-remaster-cheat-menu) · [Website](https://ntgblack.web.app/resident-evil-hd-remaster-cheats) |
| **RE HD Remaster แปลไทย** (`d3dx9_43.dll`) | Thai translation of the whole game | [Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/277) · [GitHub](https://github.com/NTGBlack/re-hd-remaster-thai) · [Website](https://ntgblack.web.app/resident-evil-hd-remaster-thai) |

## Notes

- Only for bhd.exe 1.1.0 (Steam build 24426527). On another version the mod does nothing and says so in the log.
- No game file is changed. The door's own end actions (sound, state) still run — in Skip mode the scene just plays in a few frames behind a black screen.
- **Beta:** please report any door that behaves oddly (with the log) → [Discord](https://discord.gg/U4ZAwR6mfP) or the Issues tab.

---

### ภาษาไทย
ข้ามหรือเร่งฉากเปิดประตูระหว่างห้องใน Resident Evil HD Remaster (Steam, bhd.exe 1.1.0) · mod ฟรี ห้ามขาย
กด **Alt+D** เลือกได้: Normal (ปกติ) · x2 · x4 · x8 · x16 (ยังเห็นฉากแต่เร็วขึ้น) · Skip — พอห้องเดิมมืดลง จอจะดำค้างไว้ แล้วห้องถัดไปจะค่อย ๆ ขึ้นมา**ทันทีที่โหลดเสร็จ** (ประมาณ **2 วินาที แทน 7.5 วินาที**) ใช้ได้ทั้งประตู บันได และบันไดลิง ทั้ง Jill และ Chris
ถ้าห้องยังโหลดไม่เสร็จ เกมจะรอจนโหลดเสร็จ (ถ้ารอนานกว่า 0.3 วินาที จะขึ้น "Area still loading…" กลางจอ)
**ติดตั้ง:** สำรองเซฟก่อน → Steam → คลิกขวาที่เกม → Manage → Browse local files → ก็อป `msvfw32.dll` ไว้ในโฟลเดอร์เดียวกับ `bhd.exe` (ไฟล์ .exe ของเกม) → เปิดเกม
**วิธีใช้:** กด **Alt+D** เปิดหน้าต่าง Door speed กด Alt+D ซ้ำหรือคลิกเมาส์เพื่อเลือก (จำค่าไว้ เปิดเกมครั้งหน้าก็ยังเหมือนเดิม) · ไฟล์ตั้งค่า `NTGBlack\DoorSkip.ini` · log `NTGBlack\DoorSkip_log.txt`
**ถอนการติดตั้ง:** ลบ `msvfw32.dll` (และโฟลเดอร์ `NTGBlack` ถ้าต้องการ)
**ลองด้วย:** RE HD Remaster Cheat Menu — เมนูสูตรในเกม (Alt+O) รองรับจอย · [Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/276) · [GitHub](https://github.com/NTGBlack/re-hd-remaster-cheat-menu) · [เว็บไซต์](https://ntgblack.web.app/resident-evil-hd-remaster-cheats?lang=th)
ใช้ร่วมกับ mod แปลไทย [RE HD Remaster แปลไทย](https://github.com/NTGBlack/re-hd-remaster-thai) ได้ · ไม่แก้ไฟล์ของเกม · เวอร์ชันเบต้า เจอประตูที่ทำงานแปลก ๆ แจ้งใน [Discord](https://discord.gg/U4ZAwR6mfP) พร้อมไฟล์ log

## Links

🟠 [Nexus Mods](https://www.nexusmods.com/residentevilbiohazardhdremaster/mods/282) · 🌐 [Website](https://ntgblack.web.app/resident-evil-hd-door-skip) · 💬 [Discord](https://discord.gg/U4ZAwR6mfP) · 🧡 [Ko-fi](https://ko-fi.com/ntgblack)

Not affiliated with CAPCOM. Uses MinHook (BSD-2-Clause). Mod source is not published.
