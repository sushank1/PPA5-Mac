# PPA5-Mac
PPA5-Mac — Extended

An unofficial executable patch for the FSP native Mac port that increases the internal memory budgets for large visual mods and texture-heavy setups.

Changes

Game memory limit
The original memory options were:
Automatic
2.5 GB
3 GB
3.5 GB
4 GB
5 GB
The executable was modified to support:
14,336 MB

Video-memory budget
The video-memory budget was raised to match the new game-memory value:
14,336 MB

Native engine heap
The native engine heap was increased to approximately:
2,047 MiB
This helps reduce allocation failures when loading large visual mods, weather packages, textures, and loose game assets.

Log verification
The patched port reported:
Memory limit for the game: 14336 MB
Video memory for the engine: 14336 MB
Memory target: 10035 MB

The game successfully reached gameplay while loading large assets such as:
graphics.ytd
skydome.ytd
peddamagedecals.ytd
fxweather.ytd
timecycle_mods_1.xml
visualsettings.dat

The patch does not remove all operating-system or Metal limitations. Performance can still be affected by:
- GPU memory pressure
- Metal allocation limits
- shader compilation
- texture streaming
- high draw-call counts
- incompatible visual mods
- unsupported ASI plugins
- invalid DLC overlay paths

Mod compatibility
The memory patch does not automatically make Windows mods compatible with the native Mac port.

Common compatibility problems include:
Unsupported RPF layouts
Windows-only ASI plugins
Incompatible shaders
Malformed vehicle metadata
Incorrect DLC paths
Conflicting visual files
Unsupported Script Hook features
For example, paths such as:
update/update.rpf/dlc_patch/...
may be ignored by the port when the correct loose-file structure should begin with:
update/dlc_patch/...
or:
common/data/...
depending on the original archive structure.

Performance expectations
The patch primarily reduces memory-limit crashes and failed-allocation errors. It does not guarantee higher FPS.

Large visual packages can still cause:
- frame-time spikes
- shader stutter
- longer loading times
- texture-streaming delays
- GPU saturation
- reduced FPS
