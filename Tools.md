The Discover store (hereafter referred to as 'Discover') is your main and easiest source to install additional software. The software comes in packages called `Flatpak`.

# File Transfer

- **SyncThing GTK** (Discover) / **SyncTrayzor** (Windows, [GitHub](https://github.com/canton7/SyncTrayzor)) to sync single files between Deck and PC, like [emulator](https://github.com/subworx/steamdeck/wiki/Emulation) saves or saves for [games without cloud sync](https://github.com/subworx/steamdeck/wiki/Games-without-Cloud-sync).<br>This [reddit post](https://www.reddit.com/r/SteamDeck/comments/vocyi5/start_syncthing_automatically_on_steamdeck_even/) shows a way to start the service automatically on every reboot so you don't even have to switch to Desktop mode to sync your files. Also this fixes an incompatibility in case you use Decky-Loader (plugin loader, see below).

- **Warpinator** (Discover) / **Winpinator** ([Windows](https://winpinator.swisz.cz/)) to transfer multiple large files at once, like a Steam game already downloaded to PC, a bunch of mods, or your ROM collection.

- Samba, scp as built-in methods for large transfers. Maybe describe setup later.
  - access through Dolphin file manager

# System

- **Bottles** (Discover) is a tool to manage Wine/Proton prefixes (the separate emulated Windows installations that run your Windows executables under Linux), so you can install missing libraries (Microsoft Visual C++ Redistributable and similar), edit the registry and similar.<br>There's a [guide on reddit](https://www.reddit.com/r/SteamDeck/comments/wbyilj/guide_installing_windows_gamesmodslauncher_on/) on how to use Bottles.

- **Core Keyboard** (Discover) as secondary keyboard in case the SteamOS one fails, or you need special keys like Ctrl, Alt, Function keys.

- **Disk Usage Analyzer** (Discover) to find out what takes up space on disk as "Other" in the storage settings isn't helpful at all.

- **Flatseal** (Discover) to give Flatpak applications more permissions, e.g. to allow Bottles to access the `/home/deck` directory or `/run/media/mmcblk0p1` (MicroSD location).

- **ProtonUp-Qt** to download the latest Proton-GE (allternative bleeding edge version of Valve's Proton, the compatibility layer between Linux and Windows) and add/remove Steam Compatibility Tools.

- **Protontricks** (Discover) is a wrapper to run winetricks for Proton enabled games. Winetricks installs missing runtimes and stuff like that.

# Plugins, Loaders

- **SteamTinkerLaunch** ([GitHub](https://github.com/sonic2kk/steamtinkerlaunch), [Wiki](https://github.com/frostworx/steamtinkerlaunch/wiki/), [Steam Deck Instructions](https://github.com/frostworx/steamtinkerlaunch/wiki/Steam-Deck)) originally was designed for desktop Linux PCs, but somewhat works on the Deck as well. It installs itself as Compatibility Tool and offers tons of options if selected, like running an extra executable once, start Vortex, Cheat Engine, ReShade, SpecialK and way more. This [2021 article on boilingsteam.com](https://boilingsteam.com/supercharge-steam-with-steamtinkerlaunch-stl/) explains it pretty nicely, but ignore the old installation instructions there.

- **Decky Loader** ([GitHub](https://github.com/SteamDeckHomebrew/decky-loader/), [Homepage](https://deckbrew.xyz/en/user-guide/home)) is a plugin loader that allows to extend the functionality of the system with plugins that enable themes, manual fan curve adjustment, more detailed CPU/GPU settings, saturation editing, a notebook, GameFAQs viewer, and more. The plugins are downloaded via an integrated store.

- **CrankShaft** (WEB LINK) is another plugin loader not compatible with Decky.

- **Steam-Play-None** ([GitHub](https://github.com/Scrumplex/Steam-Play-None)) is a compatibility tool in case Steam decides running a Windows binary through Proton would be better than running the actual Linux native binary (if one exists). If you have a game that runs through Proton instead of native, install this compatibility tool and assign it in the Compatility tool section of the game's properties page.

# Miscellaneous

- **SGDBoop** (Discover) is an extension that allows to installl [StreamGridDB](https://www.steamgriddb.com) images for Steam (mainly non-Steam games and emulated titles) through your browser. SteamGridDB is a huge database of icons, logos, so-called heros etc. For setup, check out the [instructions for SGDBoop](https://www.steamgriddb.com/boop). If the test popup does not show, this is due to a SteamOS bug by Valve. Open `Konsole` and run `systemctl restart --user xdg-desktop-portal`. Now the test popup will show instantly. Until Valve fixes this, the command will need to be repeated every time you switch to desktop and nothing pops up when trying to add an image to Steam. The [Various Tips](https://github.com/subworx/steamdeck/wiki/Various Tips) page shows a way to do that automatically every time you switch to desktop.

# Game Collections, Library Managers, Launchers
- **Ubisoft Connect** games can be installed and linked to Steam directly with [this reddit guide](https://www.reddit.com/r/SteamDeck/comments/y8sgos/launching_ubisoft_games_to_steam_without_going/).

- **BoilR** (Discover, or preferred release download from [GitHub](https://github.com/PhilipK/BoilR)) adds all kinds of non-Steam games to Steam and fetches cover art from SteamGridDB, kind of like Steam ROM Manager for ROMs.

# Linux

- **DistroBox** ([GitHub](https://github.com/89luca89/distrobox/blob/main/docs/posts/install_rootless.md)) allows installing a second Linux distribution in parallel, using its binaries and even graphical programs. This allows actually using package managers and similar without the changes getting lost during an OS upgrade. GamingOnLinux has good [installation instructions](https://www.gamingonlinux.com/2022/09/distrobox-can-open-up-the-steam-deck-to-a-whole-new-world/) as well.