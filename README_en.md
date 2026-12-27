# Tarkov SPT Quick Server Setup Tool

[繁體中文](README.md) ｜ **English**

A one-click server setup and connection manager for **Single Player Tarkov (SPT / SPT-AKI)**.
A simple GUI handles starting/stopping the server, connection setup, mod management and co-op multiplayer — no manual config editing.

![Dashboard](images/dashboard_en.png)

---

## Download

First check which SPT version you play, then download the matching tool:

| Your SPT version | Tool version to use | Status |
|---|---|---|
| SPT 5.0.x | **v3.x** (e.g. `Tarkov_SPT_Tool_v3.0.0.exe`) | Actively updated |
| SPT 4.1.x | **v2.x** (e.g. `Tarkov_SPT_Tool_v2.0.26.exe`) | Bug fixes only, no new features |
| SPT 4.0.13 | **v1.0.137** | Final version, no more updates |

All of them are on the **[Releases](../../releases)** page.

> **The release marked "Latest" is v1.0.137 — this is intentional.**
> It keeps the tool's "Check for updates" from telling SPT 4.0.13 players to upgrade to a version that doesn't support 4.0.
> **If you play SPT 5.0 or 4.1, don't just click Latest** — in the Releases list, pick a version starting with `v3.` for 5.0 or `v2.` for 4.1.
> "Check for updates" only offers newer versions of the same series (v2.x offers v2.x, v3.x offers v3.x).

Not sure which SPT you have? Look inside your game folder (the SPT launcher also shows the version number):

- No `SPT_Runtime` folder: 4.0
- `SPT_Runtime`, but no `GameAssembly.dll`: 4.1
- Both `SPT_Runtime` and `GameAssembly.dll`: 5.0

If you keep more than one game version installed: put each tool series in its **own folder**, and don't run v1.0.137 and v2.x at the same time.
v1.x and v2.x both keep their settings and backups in the `ToolData` folder next to the exe, so sharing one folder makes them interfere with each other (v3.x uses its own `ToolData5`).

No installation — just double-click to run.

---

## Antivirus may flag it (please read)

This tool is a single executable packaged with Python (PyInstaller). Such files are **often flagged as a virus by Windows Defender / antivirus by mistake** — a false positive, not actual malware. If it gets blocked:

1. Open **Windows Security → Virus & threat protection**.
2. Under **Protection history**, find the blocked item and choose **Allow**.
3. Or add the exe's folder to **Exclusions**.

If unsure, scan it first with an online service such as VirusTotal.

---

## Screenshots

**Connection setup** — solo / host / join a friend; fill in the IP and open the firewall in one click.

![Connection setup](images/network_en.png)

**Mod Library** — scan the mods bundled in your pack, install in one click, fully reversible.

![Mod Library](images/library_en.png)

---

## Guides (PDF)

Read a guide before downloading (click a language to preview on GitHub; also openable from the tool's "Help" tab):

- **Getting Started**:
  [English](guides/Tarkov_SPT_Tool_新手上手教學_en.pdf) ｜
  [繁體中文](guides/Tarkov_SPT_Tool_新手上手教學_zh-TW.pdf) ｜
  [日本語](guides/Tarkov_SPT_Tool_新手上手教學_ja.pdf) ｜
  [한국어](guides/Tarkov_SPT_Tool_新手上手教學_ko.pdf) ｜
  [Русский](guides/Tarkov_SPT_Tool_新手上手教學_ru.pdf) ｜
  [Українська](guides/Tarkov_SPT_Tool_新手上手教學_uk.pdf) ｜
  [简体中文](guides/Tarkov_SPT_Tool_新手上手教學_zh-CN.pdf)
- **Full Manual**:
  [English](guides/Tarkov_SPT_Tool_使用說明書_en.pdf) ｜
  [繁體中文](guides/Tarkov_SPT_Tool_使用說明書_zh-TW.pdf)

---

## Features

- Start / stop the SPT server in one click
- Connection setup: solo, host, or join — automatic IP binding
- Built-in Radmin VPN guidance for easy co-op
- Mod install & management
- Dashboard overview and quick links
- Raid Review
- Headless client management

---

## Requirements

- Windows 10 / 11
- An existing SPT (SPT-AKI) installation

---

## Support / Donate

This is a free, personal project. If it helps you, consider buying me a coffee — it keeps me motivated to maintain and improve it. Thank you!

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/george213401)

Or go directly to: <https://ko-fi.com/george213401>

---

## Disclaimer

- This tool is only for **Single Player Tarkov (SPT)**, a single-player mod. It is **not affiliated** with the official Escape from Tarkov (BSG) and does not involve official online servers.
- It does not include the game itself; install the game and mods per the official SPT instructions.
- Use at your own risk.
