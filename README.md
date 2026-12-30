# EmergeNYC House Tees

**Multiplayer testing:** [Download the latest release](https://github.com/Blackbeard375/EmergeNYC-House-Tees/releases/latest). Use the same build on both PCs. Live visibility and Ladder 75 Lieutenant and Chauffeur checks are pending.

Company station tees for 23 Manhattan and Brooklyn crews, selectable through F4.

[Download the latest Windows release](https://github.com/Blackbeard375/EmergeNYC-House-Tees/releases/latest)

## Fire Academy

v1.1 adds company tee selection for mapped Fire Academy crews when the selected riding position has a compatible stock shirt. Open **F4 → Change Uniform** to select a tee. Live Academy outfit switching and multiplayer visibility still need in-game verification.

## Install

1. Close EmergeNYC. In Steam, use **Manage → Browse local files** to open the folder containing **EMERGENYC.exe**.
2. Extract the release ZIP. For a first install, follow **READ ME FIRST.txt** to copy the bundled BepInEx loader and plugin into the game folder beside **EMERGENYC.exe**. If you have BepInEx and HouseWear 1.54.6 or earlier, copy **BepInEx/plugins/HouseWear.dll** and **Mods/local.emergenyc.housewear/mod.json** to their matching folders once.
3. Launch EmergeNYC, select a supported firefighter, and open **F4 → Change Uniform**. The first launch on a fresh install may take longer while the loader initializes.

## Automatic updates

Starting with 1.54.7, HouseWear checks GitHub on launch for signed updates matching your game build. The plugin includes the shirt artwork. It updates alongside the Mods entry and backs up the previous files. Restart after installation to use the new version. To opt out, close the game and set `Automatic = false` under `[Updates]` in `BepInEx/config/local.emergenyc.housewear.cfg`.

For a first install, choose the versioned **EmergeNYC-House-Tees** ZIP. The smaller **housewear.zip** and **housewear.txt** files are for automatic updates. BepInEx itself is updated separately.

## Supported companies

- **Manhattan:** Engines 30, 31, 32, 49, 78 and 85; Ladders 57, 66, 68, 74 and 75; Rescue 9; Squad 28.
- **Brooklyn:** Engines 214, 222, 227 and 234; Ladders 111, 123, 176 and 117; Rescue 2; Squad 252.
- **Shared options:** E30/L75 Harlem Heights and Swing the Tiller, E31/L74 Midtown Mafia, and E78/L57 Vintage.

## Multiplayer and removal

Each player installs the same release locally. The lobby does not transfer the DLL or the artwork. To remove the tees, close the game and remove **BepInEx/plugins/HouseWear.dll**.

Unofficial Windows mod. BepInEx and its third-party notices are included in the ZIP.
