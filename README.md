<div align="center">


<img width="2730" height="1536" alt="aw2" src="https://github.com/user-attachments/assets/8d054f33-a4a6-4736-b1f8-a6d79d93ba71" />

# 🔦 Alan Wake 2 VR (AW2VR) 🔦

**Play Alan Wake 2 (PC) in VR on any OpenXR headset**

![version](https://img.shields.io/badge/version-0.21.0--alpha-c8102e) ![game](https://img.shields.io/badge/game-Alan%20Wake%202-111) ![xr](https://img.shields.io/badge/OpenXR-SteamVR%20%7C%20Quest%20%7C%20Pimax%20%7C%20VDXR%20%7C%20WMR-555)

</div>

<img width="4719" height="2650" alt="aw222" src="https://github.com/user-attachments/assets/07302fd1-ff99-4c77-be5b-199c1b9c542b" />

---

## 📦 Install

| Step | |
|---|---|
| 1️⃣ | Copy **`dxgi.dll`** and **`aw2vr_config.txt`** from `mod` into the folder with `AlanWake2.exe` |
| 2️⃣ | Start your VR software, then the game |

| If… | Do this |
|---|---|
| 🔁 `dxgi.dll` does not load | Use `mod\alternative\version.dll` instead (never both) |
| 🧩 Another mod is already `dxgi.dll` / `version.dll` | Rename it to `dxgi_chain.dll` / `version_chain.dll` - AW2VR loads it |
| 🔒 Game folder not writable | Settings and logs go to `%LOCALAPPDATA%\AW2VR` |
| 🗑️ Uninstall | Delete `dxgi.dll` (or `version.dll`), `aw2vr_config.txt` and the `AW2VR` folder |

The game always runs in a window in VR; your own game settings file is not changed.

---
## ✨ Features

| | Feature | |
|---|---|---|
| 👓 | **Stereo Rebuild** (default) | Both eyes new every frame at the game's full frame rate: one eye drawn, the other rebuilt with its own last real pixels |
| 🖥️ | **Any headset** | Your headset's own resolution, shape and FOV, read from the runtime - canted, wide and tall displays too |
| 🧭 | **6DOF head tracking** | On the game's own camera; level horizon, shake filters, recentre with Space / F9 |
| 🧍 | **First person** (End) | Eyes on the character's head bone |
| 🎯 | **Head aim** | The game's aim follows your look (off / while aiming / always) |
| 🧾 | **HUD as its own layer** | Scaled to 0.30, at 1.5 m depth, steady and clean in both eyes; world markers stay on their objects. The monitor shows no HUD while you play |
| 🎬 | **Flat screen** | Pause menus, loading screens and video cutscenes on a big cinema screen (F6 holds it) |
| 🪞 | **Symmetric view + width trim** | Correct shadows and lighting without drawing the far sides: about 1.07 x the headset's own width, on any headset |
| 🧩 | **Edge fill** | The rim past the picture shows what the eye saw there last, at full sharpness, the same in both eyes |
| ⚡ | **Performance** | Foveated rendering, no pop-in at the edges, full-rate frame pacing |
| 🎛️ | **VR panel** | In the headset, every setting and hotkey; gamepad, keyboard, mouse |
| 🧬 | **Version and store agnostic** | Everything in the game found by pattern, nothing by address |

---

## 👓 Stereo methods

| F8 | Method | Each eye gets | Graphics power |
|---|---|---|---|
| 1 | 🥇 **Stereo Rebuild** | New every frame: drawn, or rebuilt from the other eye + its own last picture | Lowest |
| (2) | 🌀 **Stereo Warp**, hidden: Advanced → **Show Stereo Warp** | New every frame: drawn, or made from both eyes' newest pictures; works with or without DLSS / FSR vectors | Low + ~700 MB video memory |
| 2 | 🔄 **Synchronized** | Its own picture, same moment, world moves at half rate | High |
| 3 | ↔️ **Alternate eye** | Its own picture, the eyes one frame apart | High |
| 4 / 5 | 🎬 Mono / flat screen | One picture | Lowest |

---

## 🎮 Controls

| ⌨️ Keyboard | 🎮 Gamepad | Action |
|---|---|---|
| `Insert` | hold `L3 + R3` | VR panel |
| | hold `D-pad down` (0.6 s) | Decoupled pitch on / off |
| `Space` / `F9` | – | Recentre |
| `F8` | – | Stereo method / mono / flat screen |
| `F7` | – | Hide / show the HUD |
| `F6` | – | Flat screen on / off |
| `End` | – | First person on / off |
| `Delete` | – | Screenshot of the left eye |

More on the panel's **Hotkeys** tab.

---

## ❓ Problems

| Problem | Fix |
 VR panel → View → **Make a report folder**, zip it, send it with what you did. `SETUP` lines in `AW2VR\aw2vr.log` list setup problems |

## 🙏 Credits

| Who | What |
|---|---|
| **mark-mon** | The VR framework AW2VR is built on: XrBridge OpenXR host, vrkit VR panel, proxy loader, Stereo Rebuild |
| **tig3rmast3r** | OSR, the reconstruction inside Stereo Warp (OFXR-Bridge / larp-vr, LGPL-3.0) |
| **Tsuda Kageyu** | MinHook (BSD 2-Clause) |
| **Omar Cornut** | Dear ImGui (MIT) |
| **Khronos Group** | OpenXR SDK and loader (Apache 2.0) |

AW2VR is distributed under the GPL-3.0 - texts in `licenses`, full source in `source`.

Alan Wake 2 is a trademark of Remedy Entertainment. Unofficial fan mod; no game files included.
