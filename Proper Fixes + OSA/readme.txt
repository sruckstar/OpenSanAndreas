Proper Fixes + OSA - compatibility patch

Install with modloader next to both mods:
    modloader\OSA
    modloader\Proper Fixes
    modloader\Proper Fixes + OSA      <- this folder

OSA replaces a few texture dictionaries and collision archives whole. This patch merges them with the
Proper Fixes versions: Proper Fixes' textures (with mipmaps) and collision, plus only what OSA added or
changed. It also rebuilds the Santa Maria terrain on the Proper Fixes mesh to match its sidewalk.
Keep the folder name: with equal priorities modloader lets the folder that sorts last win.
If you set priorities explicitly, give the patch a higher priority than both mods in
modloader.ini, [Profiles.Default.Priority].

With RoSA Project Evolved and its build of Proper Fixes the game crashes at start unless the priorities are
set (RoSA's archives replace Proper Fixes' ones and the game runs out of collision slots). Add to
modloader\modloader.ini, section [Profiles.Default.Priority]:
    proper fixes = 60
    proper fixes + osa = 61

Built by tools/pf_patch.py from the installed Proper Fixes; rebuild it after updating Proper Fixes.

Contains parts of Proper Fixes by MixMods.com.br and its community:
https://www.mixmods.com.br/2022/01/sa-proper-fixes/
