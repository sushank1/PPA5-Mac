<div align="center">

# 🚀 PPA5-Mac — Extended


**An unofficial executable patch for the FSP native Mac port that blows past the stock memory ceilings, built for large visual mods and texture-heavy setups.** 🎨🔥

</div>

---

## ✨ What's This?

The stock Mac port ships with some pretty modest memory options. If you've ever tried loading a big weather pack, a 4K texture overhaul, or a pile of loose game assets and watched it fall over with an allocation failure... this patch is for you. 🫡

---

## 🔧 What Changed

### 🎮 Game Memory Limit

| | Options |
|---|---|
| 🐢 **Before** | `Automatic` · `2.5 GB` · `3 GB` · `3.5 GB` · `4 GB` · `5 GB` |
| 🚀 **After** | **`14,336 MB`** *(14 GB!)* |

### 🖼️ Video-Memory Budget

Raised to match the new game-memory value:

> **14,336 MB** 📈

### ⚙️ Native Engine Heap

Increased to approximately:

> **2,047 MiB** 🧱

This helps cut down on allocation failures when loading large visual mods, weather packages, textures, and loose game assets.

---

## 🧪 Verified in the Logs

The patched port reports:

```
Memory limit for the game:  14336 MB
Video memory for the engine: 14336 MB
Memory target:               10035 MB
```

✅ The game successfully reached gameplay while loading heavy assets like:

- 🎨 `graphics.ytd`
- 🌌 `skydome.ytd`
- 🩹 `peddamagedecals.ytd`
- ⛈️ `fxweather.ytd`
- 🕐 `timecycle_mods_1.xml`
- 👁️ `visualsettings.dat`

---

## ⚠️ 

This patch raises the memory budgets. It does **not** remove every limit in the stack. Performance can still be affected by:

- 🎞️ GPU memory pressure
- 🍎 Metal allocation limits
- 🔨 Shader compilation
- 📦 Texture streaming
- 🎯 High draw-call counts
- 💥 Incompatible visual mods
- 🔌 Unsupported ASI plugins
- 🗂️ Invalid DLC overlay paths

---

## 🧩 Mod Compatibility

> 🛑 **Heads up:** this patch does *not* automatically make Windows mods work on the native Mac port.

### Common troubleshooting culprits

| 🚨 Problem | 💡 What it means |
|---|---|
| 📚 Unsupported RPF layouts | The port may not read the archive structure |
| 🔌 Windows-only ASI plugins | They simply won't run on the Mac port |
| 🎨 Incompatible shaders | Visual glitches or failed loads |
| 🚗 Malformed vehicle metadata | Vehicles that won't spawn or behave |
| 🛣️ Incorrect DLC paths | Content silently ignored |
| ⚔️ Conflicting visual files | Mods fighting each other |
| 📜 Unsupported Script Hook features | Scripts that never fire |

### 🗺️ Path Example

Paths like this may be **ignored** by the port: ❌

```
update/update.rpf/dlc_patch/...
```

The correct loose-file structure should begin with: ✅

```
update/dlc_patch/...
```

or:

```
common/data/...
```

...depending on the original archive structure.

---

## 📊 Performance Expectations


It primarily reduces **memory-limit crashes** and **failed-allocation errors**. It does **not** guarantee higher FPS.

Large visual packages can still cause:

- 📉 Frame-time spikes
- ✨ Shader stutter
- ⏳ Longer loading times
- 🐌 Texture-streaming delays
- 🔥 GPU saturation
- 🎬 Reduced FPS

---

## 📝 TL;DR

| | |
|---|---|
| ✅ **Does** | Raise memory limits, reduce allocation failures, let heavy mod setups load |
| ❌ **Doesn't** | Boost FPS, fix incompatible mods, bypass Metal/OS limits |

---

<div align="center">

### ⚠️ Unofficial · Use at your own risk · Back up your files first 💾

Made with ❤️ for the Mac modding crowd 🍎🛠️

</div>
