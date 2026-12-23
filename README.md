# EmergeNYC House Tees

Company-specific station tees for 23 Manhattan and Brooklyn crews, selectable in the F4 uniform menu.

[Download v1.0](https://github.com/Blackbeard375/EmergeNYC-House-Tees/releases/tag/v1.0)

## Install on Windows

1. Close EmergeNYC. In Steam, use **Manage > Browse local files** to open the folder containing EMERGENYC.exe.
2. Install [BepInEx 6 for Unity IL2CPP Windows x64](https://docs.bepinex.dev/master/articles/user_guide/installation/unity_il2cpp.html) if needed. Launch once to initialize the loader, then close the game. This package was built with BepInEx 6.0.0-be.794.
3. Extract the release ZIP and copy its BepInEx folder into EmergeNYC. The DLL should end up at BepInEx/plugins/HouseWear.dll. Replace any older copy of that DLL.
4. Launch EmergeNYC, select a supported crew member, and open **F4 > Change Uniform** to choose the tee.

## Multiplayer

Each player installs the same release locally. House Tees renders its artwork locally and does not transfer the mod or its artwork through the lobby. Outfit visibility and switching across two clients still need verification.

## Supported companies

- **Manhattan:** Engines 30, 31, 32, 49, 78 and 85; Ladders 57, 66, 68, 74 and 75; Rescue 9; Squad 28.
- **Brooklyn:** Engines 214, 222, 227 and 234; Ladders 111, 123, 176 and 117; Rescue 2; Squad 252.
- **Shared options:** E30/L75 Harlem Heights and Swing the Tiller, E31/L74 Midtown Mafia, and E78/L57 Vintage.

To uninstall, close EmergeNYC and remove BepInEx/plugins/HouseWear.dll. For troubleshooting, look for House Wear and the F4 hooks message in the BepInEx log.

Unofficial mod. EmergeNYC and BepInEx are installed separately.
