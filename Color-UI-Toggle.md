# 🌈 Color UI Toggle

**21 color themes + original colors for inZOI. ♡**

Color UI Toggle recolors supported HUD and menu widgets through UE4SS. Cycle palettes with **Ctrl + Alt + Shift + C**. Release and press again to advance.

## ♡ All 22 modes

1. Pink
2. Baby Pink
3. Hot Pink
4. Lavender
5. Black
6. Mint-Choco
7. Neapolitan
8. Red
9. Orange
10. Yellow
11. Green
12. Blue
13. Violet
14. Pastel Red
15. Pastel Orange
16. Pastel Yellow
17. Pastel Green
18. Pastel Blue
19. Pastel Violet
20. Rainbow
21. Pastel Rainbow
22. Off

Baby Pink uses #F2BDCF with #DC507F accents. Hot Pink combines softer pink panels with deeper accents. Mint-Choco pairs mint panels with chocolate buttons and Zoi card surfaces, plus cream text. Neapolitan combines vanilla panels, strawberry-pink buttons and card surfaces, and chocolate details.

## ♡ Installation

1. Close inZOI.
2. Install a compatible UE4SS version from the [official releases](https://github.com/UE4SS-RE/RE-UE4SS/releases).
3. Extract the Color UI Toggle release ZIP.
4. Copy the `ColorTogglerUI` folder into your UE4SS `Mods` directory.
5. Add or update `ColorTogglerUI : 1` once in that directory's `mods.txt`.
6. Disable other interface recoloring mods to avoid conflicts.
7. Launch inZOI.

The installed script should be at

```text
inZOI/BlueClient/Binaries/Win64/ue4ss/Mods/ColorTogglerUI/Scripts/main.lua
```

## ♡ Theme memory and Off

Each switch saves the palette name in `ColorTogglerUI/Scripts/theme.txt`. The script reads that selection on startup, including Off. Baby Pink is the default when a valid saved selection is unavailable. The settings file needs write access.

Off restores the original colors captured from supported widgets. Cross-session restoration is implemented and awaiting confirmation across a full game restart.

## ♡ Compatibility and current testing

HUD recoloring and palette switching have been tested in-game by the player. Coverage depends on exposed widget properties and names. Some material-rendered, baked, or Slate-only interface elements may retain their original colors.

Emotion and mood widgets are excluded by name. CyberCore and FamilyTies names are also excluded. Anonymously named widgets require further compatibility checking.

The latest location-pin, phone-icon, Mint-Choco card, and Neapolitan updates require an in-game appearance check. The brief palette-name notification uses native HUD messages and its visibility requires confirmation.

## ♡ Downloads, source, and contributions

Find official downloads on [CyberStudios' Nexus profile](https://www.nexusmods.com/cyberthreed). The direct mod listing will be linked when confirmed.

Read the [ColorTogglerUI source](https://github.com/cyberthreed/CyberStudios-ModKit/tree/main/ColorTogglerUI). Submit changes through GitHub pull requests for review, verification, and approval. Redistribution follows the applicable repository license and any previously granted permissions.

[ModKit guide](ModKit) · [Illustrated ModKit page](https://cyberthreed.github.io/CyberStudios/projects/modkit.html#color-ui-toggle)
