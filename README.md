# aoe1-ddraw-fps

A minimal **ddraw.dll proxy wrapper** for **Age of Empires 1** (and other
DirectDraw games) that draws a live **FPS counter** in the top-left corner of
the screen.

```
FPS: 30
```

---

## How it works

Windows loads `ddraw.dll` from the **game folder first**, before looking in
System32. This wrapper sits in that slot:

1. On load it finds and loads the real `System32\ddraw.dll`.
2. Every exported symbol the game calls is forwarded to the real DLL.
3. `DirectDrawCreate` returns a thin COM wrapper around `IDirectDraw`.
4. That wrapper intercepts `CreateSurface` for the **primary surface**.
5. The primary surface wrapper hooks **`Flip`** (and `Blt` as fallback).
6. Each hook ticks the FPS counter and renders the text via GDI before
   passing the call through to the real surface.

No memory patching, no injected threads, no external dependencies.

---

## Installation

1. Download `ddraw.dll` from the [latest release](../../releases/latest).
2. Copy it next to `empires.exe` (typically
   `C:\Program Files (x86)\Microsoft Games\Age of Empires\`).
3. Launch the game — the yellow FPS counter appears immediately.

To **remove**, simply delete the `ddraw.dll` you copied.

---

## Configuration

Open `aoe1fps.ini` (created automatically next to `ddraw.dll` on first run —
feature coming soon) or edit the constants at the top of `fps_overlay.h`:

| Symbol | Default | Meaning |
|---|---|---|
| `posX` | `8` | X pixel offset of the counter |
| `posY` | `8` | Y pixel offset |
| `textColor` | Yellow | GDI `COLORREF` for the text |
| `shadowColor` | Black | 1-px shadow for readability |
| `enabled` | `true` | Set to `false` to disable at compile time |

---

## Building

### Requirements

| Tool | Version |
|---|---|
| Visual Studio | 2019 or 2022 (Desktop C++ workload) |
| Windows 10/11 SDK | any recent |
| CMake | ≥ 3.20 |

> **Must build as x86 (32-bit)** — Age of Empires 1 is a 32-bit process.

```powershell
# Clone
git clone https://github.com/YOUR_USERNAME/aoe1-ddraw-fps.git
cd aoe1-ddraw-fps

# Configure — note -A Win32
cmake -B build -A Win32 -DCMAKE_BUILD_TYPE=Release

# Build
cmake --build build --config Release

# Output
# build\Release\ddraw.dll
```

GitHub Actions builds automatically on every push; grab the DLL from the
**Actions → latest run → Artifacts** panel without installing Visual Studio.

---

## Compatibility

Tested / expected to work with:

| Game | Status |
|---|---|
| Age of Empires (1997) | ✅ Primary target |
| Age of Empires: The Rise of Rome | ✅ Same engine |
| Command & Conquer (95) | ✅ (uses same DirectDraw 1 path) |
| Any DirectDraw 1–7 game | 🟡 Should work; report issues |

---

## Troubleshooting

**FPS counter not visible**
- Make sure you placed the DLL next to the `.exe`, not in System32.
- Some builds of AoE use `Blt` instead of `Flip`; both are hooked.

**Game crashes on start**
- Check that you have a 32-bit build (`file ddraw.dll` should say
  `PE32` not `PE32+`).

**Conflict with another wrapper (e.g. DDrawCompat)**
- Chain them: rename DDrawCompat's DLL to `ddraw_real.dll` and adjust
  `Proxy_Init` to load that instead of the system copy.

---

## License

MIT — do whatever you want, no warranty.
