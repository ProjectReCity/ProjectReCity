<div align="center">

<img src="assets/logo.svg" alt="Project ReCity logo" width="160">

# Project ReCity

**The next big open-world city, rebuilt natively for the PC — from the copy you already own.**

A static recompilation of Grand Theft Auto VI (Xbox Series, v1.0.2.1) into a native Windows program with a Vulkan
renderer. You bring the game. ReCity brings the toolchain.

</div>

---

## 🌆 The idea

Consoles and PCs now speak the same CPU language. The Xbox Series runs x86-64, so the game's machine code does not
need an emulator: ReCity loads it like any Windows program and swaps the console's system libraries for its own.
What *does* need translating is the graphics: every precompiled AMD RDNA2 GPU program in the game is rewritten as
SPIR-V and handed to Vulkan, and the console's flavour of Direct3D 12 is rebuilt on top of Vulkan.

```mermaid
flowchart LR
    A[Your Xbox Series package] --> B{make_game.py}
    B --> C[Shaders<br/>RDNA2 ➜ SPIR-V]
    B --> D[Assets<br/>models · textures · audio]
    B --> E[Runtime<br/>gta6rt loader + shims]
    C --> F[Pipeline cache<br/>for your GPU]
    E --> G((Native PC build<br/>Documents\ReCity))
    D --> G
    F --> G
```

Everything happens locally. Nothing from the game is in this repository, nothing is downloaded, and nothing the build
produces should ever leave your machine.

> [!WARNING]
> **ReCity contains no game files, no keys and no executable, and it will not tell you how to obtain them.** It only
> reads a package whose files are already plain on disk; it does not decrypt anything or bypass any protection. The
> shaders, assets and saves it generates come from *your* copy — keep them to yourself.

## 📍 Where we are

**The game does not boot yet.** Everything that can be prepared without the game's executable is prepared, so the
first real boot attempt can start the day a developer has one.

This table includes the upstream Leonida work merged on 2026-11-24 (Leonida `2d53a80`, 2026-11-23; see
[License and credits](#license-and-credits)).

| Area | Progress | Notes |
|---|---|---|
| 🔍 Copy detection & checks | done | v1.0.2.1, every file's size and SHA-256 |
| 🎨 Shader extraction | 26,503/26,503 | carve → unpack → disassemble |
| 🧠 Shader translation (RDNA2 → SPIR-V) | 26,503/26,503 | all translated with LLVM 23 (Linux and Windows); all pass `spirv-val` since `dcd8ecf` fixed the last two (Leonida's reruns) |
| 🌊 Wave64 on NVIDIA / Intel | partial | compute & mesh exact via emulation; VS/PS/GS cross-half ops approximate |
| 🧪 Translator on real GPUs | 30+ GPU/driver combos | NVIDIA Turing→Blackwell, AMD GCN3→RDNA4, Intel, Apple M1, llvmpipe |
| 🧱 Models | 382,781 decoded | OBJ with names, UVs, materials; zero decode failures over ten archives; full `levels.rpf` OBJ export pending |
| 🖼️ Textures | mostly | DDS export; clean-room BCPack decoder for BC1–BC7; chunks that need a history table are recorded, not guessed |
| 🔊 Audio | done | lossless Ogg Opus, PCM WAV, XMA2 via ffmpeg |
| 📻 Radio & music data | measured | 1,589 records with exact durations; no per-track offsets |
| ⚙️ Loader & system shims | stand-in only | runs a test executable end to end; controllers through GameInput on SDL3; `--trace-d3d12`; Leonida's contributors report boot attempts reaching the 13th known stop, not reproduced here |
| 🖥️ Xbox D3D12 → Vulkan | in progress | resources, root signatures, pipelines and draws run on Vulkan; `PresentX` wired; console list tail and descriptor-table records still open |
| 🌐 Ray tracing (BVH) | in progress | BLAS/TLAS built on the GPU in the console's BVH4 layout; serialization not done |
| 🧩 Mods | early | `Mods.bat` manager, archetype swaps and first-person camera loaded; they take effect once the game's lookup is hooked |
| 🎮 Playable | not yet | — |

The full breakdown, with the evidence behind every line, lives in ROADMAP.md. To measure the state of
your own checkout, run `python -I tools/progress_dashboard.py --out <folder outside the repo>`.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [ProjectReCity-x64.7z](../../releases) | Run installer → launch ReCity |
| **Linux x64** | [ProjectReCity-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [ProjectReCity-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

You need your own copy of the Xbox Series package (v1.0.2.1), a Windows 10/11 PC and roughly **400 GB** of scratch
space (as Windows Explorer counts it).

## ❓ FAQ

**Can I play it?** Not yet. See [Where we are](#-where-we-are).

**Will you share a ready-made build?** No. ReCity is built on your PC from your copy, and its output must stay there.

**Why Xbox and not PlayStation?** The Xbox Series CPU and executable format are close enough to Windows that the game
code can run natively; only the system libraries and the GPU need rebuilding.

**Which GPUs?** Anything with a modern Vulkan driver. AMD runs 64-wide shader waves natively; NVIDIA and Intel use the
built-in wave64 emulation, switched on automatically.

**What is actually in this repository?** Tooling only: build scripts, the shader translator, asset readers and the
runtime. It holds no code or assets from the game, needs your own copy to do anything, and is not affiliated with
the game's publisher.

## License and credits

Project ReCity is free software under the **GNU General Public License v3.0 or later**; see LICENSE.
Third-party code keeps its own license.

- **Leonida** by ItsNotRexed and its 650+ contributors (GPL-3.0-or-later). Project ReCity is derived from it and has
  been modified since 2026-11-22; CHANGELOG.md lists the changes. Leonida's history up to `2d53a80`
  (2026-11-23) is merged here, every commit with its original author, date and message, so `git log` and
  `git blame` show who wrote what. Commits after 2026-11-22 have new ids here (Leonida's `2d53a80` is `8678255`): a
  Microsoft SDK cache committed by mistake was removed from the history (see the CHANGELOG). The original repository
  (`ItsNotRexed/Leonida`) is no longer on GitHub; references such as "Leonida #313" in the docs are its issue and
  pull-request numbers.

Another runtime ships in `ports/` as a **separate program**, with its full history, its
authors and its own licence. ReCity's own files (`runtime/`, `tools/`, `scripts/`, …) contain none of its code;
what may be taken from it is in docs/related_projects.md:

- [xcl](https://github.com/ivall/xcl) by ivall and 60 contributors, in `ports/xcl`: an Xbox Series compatibility
  layer for Windows, in Rust, that translates RDNA2 shaders to DXIL. **GPL-2.0-only**, which cannot be combined with
  this project's licence: it stays a separate work next to ReCity, and only facts it measured are reused.

Grand Theft Auto and all related names are trademarks of their owners. This project is not affiliated with or
endorsed by them.
