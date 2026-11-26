# VTX Fulmen

VTX Fulmen is a desktop API client — HTTP, GraphQL, WebSocket, SSE, gRPC, SOAP and MCP — in the spirit of
Postman and Apidog. Everything stays on your computer: no account, no cloud.

**This repository holds the release files only.** Get VTX Fulmen from
[**Releases → the latest one**](https://github.com/tanawat011/vtx-fulmen-release/releases/latest):

| Your computer | The file to download |
| --- | --- |
| Mac (Apple silicon or Intel) | the `macos-universal` zip — unzip it and move **VTX Fulmen** to Applications |
| Windows 10 / 11 | the `windows-x64` zip — no installer: unzip it anywhere and run `VTX Fulmen.exe` |

`SHA256SUMS.txt` lists each file's SHA-256.

Releases up to 0.55.4 had a dmg for each kind of Mac and a Windows installer; 0.56.0 and 0.57.0 one dmg for both
kinds of Mac; from 0.58.0 the Mac download is a zip of the app.

VTX Fulmen was called Arccc up to 0.52.0: those releases keep the `Arccc_<version>_…` file names. Installing VTX Fulmen keeps the data Arccc had. This repository used to be `arccc-releases`, then `fulmen-releases` — the old addresses still lead here.

## The first time you open it

VTX Fulmen is not signed yet, so your computer asks once.

- **macOS 15 and later:** open it, click Done, then System Settings → Privacy & Security → Open Anyway (next to "VTX Fulmen").
- **macOS 14 and earlier:** right-click VTX Fulmen in Applications → Open → Open.
- **Windows:** right-click the zip → Properties → tick Unblock → OK, before unzipping. If "Windows protected your PC" shows, click More info → Run anyway.

## Where your data lives, and updating on Windows

From 0.57.0 the Windows zip keeps its data on your PC, like an installed copy (`%APPDATA%\tech.vithi.fulmen` from 0.58.0, which moves it there from `%APPDATA%\com.vithitech.arccc` the first time — Settings → About shows it). To update: quit VTX Fulmen, unzip the new version anywhere, run it.

Coming from 0.56.0's zip or older, whose data is in a `data` folder next to the old `VTX Fulmen.exe`: copy the new exe into that folder (it keeps working from there), or run it from a new folder and choose **Bring its data from that folder…** on the empty screen (or Ctrl+K). VTX Fulmen copies the data to your PC, checks every file, and leaves the old folder as it was. To carry it on a USB stick instead, put an empty file named `fulmen.portable` next to `VTX Fulmen.exe` (`arccc.portable` works too).

## New to it?

Open the sample project (on the first screen, or ⌘K / Ctrl+K → Open the sample project): a small shop API that
VTX Fulmen's own mock answers on your computer, with a list of things to try.

## Updates

From 0.59.0, VTX Fulmen asks you once whether to check for updates. Only after **Check daily** does it ask GitHub, once a day,
for the latest release here, and tell you when a newer one is out; GitHub sees your IP address and the version you
run. It never downloads or installs anything by itself. Settings → About → Updates changes the answer, and **Check for
updates** there asks once whenever you like.

## Found a problem?

In VTX Fulmen: ⌘K (Ctrl+K on Windows) → Report a problem… It puts what happened together with the version, your
operating system and the last things the app did, with secret values hidden. Copy it and send it to whoever
gave you VTX Fulmen.

---

**ภาษาไทย:** VTX Fulmen เป็นโปรแกรมยิง API แบบ Postman / Apidog ข้อมูลอยู่ในเครื่องทั้งหมด ไม่มีบัญชี ไม่มี cloud ·
(เดิมชื่อ Arccc — ข้อมูลเดิมอยู่ครบ) · ดาวน์โหลดจาก [Releases](https://github.com/tanawat011/vtx-fulmen-release/releases/latest) — Mac (ทั้งชิป M และ Intel) เอา zip ที่มีคำว่า `macos-universal`,
Windows เอา zip ที่มีคำว่า `windows-x64` (แตก zip แล้วเปิดได้เลย ไม่ต้องติดตั้ง — ข้อมูลเก็บในเครื่องที่ `%APPDATA%\tech.vithi.fulmen` อัปเดต = ปิดแอป แตก zip ใหม่ เปิด · ใช้ zip รุ่นเก่าอยู่: เปิดตัวใหม่แล้วกด Bring its data from that folder… เลือกโฟลเดอร์เก่า) · ยังไม่ได้ sign: ครั้งแรกต้องกดอนุญาต (ดูข้างบน) ·
เจอปัญหา: ในแอปกด ⌘K / Ctrl+K → Report a problem… แล้ว copy ข้อความส่งมา
