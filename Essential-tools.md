The Discover store (hereafter referred to as 'Discover') is your main and easiest source to install additional software. The software comes in packages called `Flatpak`.

# File Transfer

- SyncThing (Discover)/ SyncTrayzor (Windows, [GitHub](https://github.com/canton7/SyncTrayzor)) to sync single files between Deck and PC, like emulator (WIKI PAGE LINK) saves or saves for [games without cloud sync](https://github.com/subworx/steamdeck/wiki/Games-without-Cloud-sync).

- Warpinator (Discover)/ Winpinator ([Windows](https://winpinator.swisz.cz/)) to transfer multiple large files at once, like a Steam game already downloaded to PC, a bunch of mods, or your ROM collection.

- Samba, scp as built-in methods for large transfers. Maybe describe setup later.
  - access through Dolphin file manager

# System

- Bottles (Discover) is a tool to manage Wine/Proton prefixes (the separate emulated Windows installations that run your Windows executables under Linux), so you can install missing libraries (Microsoft Visual C++ Redistributable and similar), edit the registry and similar. 

- Core Keyboard (Discover) as secondary keyboard in case the SteamOS one fails, or you need special keys like Ctrl, Alt, Function keys.

- Disk Usage Analyzer (Discover) to find out what takes up space on disk as "Other" in the storage settings isn't helpful at all.

- Flatseal (Discover) to give Flatpak applications more permissions, e.g. to allow Bottles to access the `/home/deck` directory or `/run/media/mmcblk0p1` (MicroSD location).

- ProtonUp-Qt to download the latest Proton-GE (allternative bleeding edge version of Valve's Proton, the compatibility layer between Linux and Windows) and add/remove Steam Compatibility Tools.

# Plugins, Loaders

- [SteamTinkerLaunch](https://github.com/frostworx/steamtinkerlaunch/) ([Wiki](https://github.com/frostworx/steamtinkerlaunch/wiki/), [Steam Deck Instructions](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Deck)) originally was designed for desktop Linux PCs, but somewhat works on the Deck as well. It installs itself as Compatibility Tool and offers tons of options if selected, like running an extra executable once, start Vortex, Cheat Engine, ReShade, SpecialK and way more. This [2021 article on boilingsteam.com](https://boilingsteam.com/supercharge-steam-with-steamtinkerlaunch-stl/) explains it pretty nicely, but ignore the old installation instructions there.

- [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader/) ([Homepage](https://deckbrew.xyz/en/user-guide/home)) is a plugin loader that allows to extend the functionality of the system with plugins that enable themes, manual fan curve adjustment, more detailed CPU/GPU settings, saturation editing, a notebook, GameFAQs viewer, and more. The plugins are downloaded via an integrated store.

- CrankShaft (WEB LINK) is another plugin loader not compatible with Decky.