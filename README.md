# FunkinCpp

A reimplementation of Friday Night Funkin' for the PSVita & Nintendo Wii.

> [!CAUTION]
> This project was made with AI assistance. | Funkin' Cpp's Wii port is discontinued and will no longer be updated.

The Wii version needs to load in cache all the images and heavy files, first boot might take a few mins; same for when you add mods.

The PSVita version **kinda** does the same, all it does at the start is compile the shaders!

For the Wii version, all controllers work, you can even point with your Wiimote!

Limitations:

Not all mods are supported or work without issues (Mod menu is on settings!).

Shaders are not supported (on the wii version), same as videos.

## SETUP

> [!CAUTION]
> IF you decide to grab the assets folder from your local copy of Funkin', you won't be able to play "Spaghetti" due to the fact the song itself is embedded into the executable in the original game!

### PSVita

- Download the VPK from the releases page
- Grab the Funkin' assets from [here](https://github.com/FunkinCrew/funkin.assets/tree/724eba9de9e76761d9cefd52169926bc51c760a5)
- Extract them to ux0:data/FunkinCpp/assets
- Install the game & then play!

### Wii

- Grab the ZIP from the releases page
- Grab the Funkin' assets from [here](https://github.com/FunkinCrew/funkin.assets/tree/724eba9de9e76761d9cefd52169926bc51c760a5)
- Extract the zip to your Wii's SD card
- Extract the Funkin' assets to apps/FunkinCpp/assets
- Run the game from the Homebrew Menu!

## CREDITS

* cy (me!) - FunkinCpp, PSVita port, Wii cursor assets
* FreddySP - Wii Port
* Claudicus (Claude) - Optimizations for the Wii
