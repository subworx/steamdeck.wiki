# Set a password

Quite some stuff here requires root/sudo (superuser do) permissions to change something in the system, which requires setting a password for your deck user.
- Switch to Desktop mode.
- Search the Applications menu for `Konsole` and open that.
- Type `passwd`. A prompt to enter your new password shows up. 
- Type (and memorize!) whatever you want. You will **not** see any visual feedback, just keep typing and press Enter. A "Confirm password" prompt will appear, so do that and type the password again.

# Reset password
Should you ever need to reset the password, this can be done without wiping the deck by creating a SteamOS installation stick, booting it and, instead of installing, using the included shell to remove the custom password files to revert back to no password at all.

A nice guide can be found on [reddit](https://www.reddit.com/r/SteamDeck/comments/xrez82/unable_to_reset_your_admin_password_try_this/).

# Remote access via SSH

Using ssh/puTTY to connect from PC to the Deck with a command line can be quite nice for doing tasks without leaving game mode, e.g. moving files around or getting temperature sensor readings while playing.
- Switch to Desktop mode.
- Search the Applications menu for `Konsole` and open that.
- `sudo systemctl enable sshd` - enter the password you set before. Note you will **not* receive any visual feedback while typing.
- `sudo systemctl start sshd` - no password required here as `sudo` caches access for a while.
- Now from your computer, use ssh or puTTY to connect to the Deck's IP on port 22. Login as user `deck`, use the password you set before.

# Mouse controls for Desktop mode
- In Desktop mode, open the Steam client, menu Steam -> Settings -> Controller.
- Click the button "Desktop Configuration".
- Adjust to your liking. Example: RB/RT = left mouse click (for right handed people), LB/LT = right mouse click, X = Space, A = Return, B = Escape, Y = Tab, one of the back buttons = F11 (browser fullscreen), left touchpad = scroll wheel (turn up sensitivity, move finger in circular motion), left touchpad press = right mouse click, dpad directions = arrow keys up/down/left/right.

A [nearly excessive guide to Steam Input](https://steamcommunity.com/sharedfiles/filedetails/?id=2804823261) can be found in the Steam Community.

# File paths on your Deck
This! Is! LINUX! \*kick\*. 

In contrast to Windows `C:\`, in Linux paths are separated with `/` and no drives exist, everything can be found under `/` (root directory, not to be confused with the user `root`'s home directory `/root`).

Your home directory (equivalent to `C:\Users\YourUserName`) is `/home/deck` (since the default username is `deck`). This can be shortened to `~`, so if you need to change to `/home/deck/Desktop`, you can instead type `~/Desktop`.

This is an incomplete list of the most important locations:

```
/      # root
└ home
│ └ deck                      # this is '~'
│   └ .config                 # configuration data for the OS and several emulators, Decky plugins, the whole Ryujinx storage, Yuzu settings, ...
│   └ .local
│   │ └ share                 # mixed data: Steam downloads and data, saved games, etc
│   │   └ Steam
│   │   │ └ controller_base   # basic controller mappings
│   │   │ │ └ templates       # place controller templates here, e.g. when you don't like EmuDeck but want to take over their controller profiles
│   │   │ └ steamapps
│   │   │ │ └ common          # game files, you'll visit this directory often if modding is your thing
│   │   │ │ | └ Steam Controller Configs/<YourSteamID>/config  # custom controller configurations
│   │   │ │ └ compatdata      # contains the Proton prefixes for each game that runs through any compatibility layer, i.e. not native for Linux
│   │   │ │ │ └ <appID>/pfx/drive_c   # The virtual C: drive for game <AppID>. Saves may be further down in '/users/steamuser/' somewhere
│   │   │ └ userdata/<YourSteamID>
│   │   │   └ <appID>/remote  # save/config data for several games. Find AppID by e.g. opening the game's store page and look for the number in the URL
│   │   │   └ config/grid     # location where SteamGridDB places imagery for non-Steam apps
│   │   └ yuzu                # saves, NAND etc for the yuzu emulator
│   │     └ nand/user/save/0000000000000000/32-character-long-directory     # all yuzu save games, sync this with SyncThing
│   └ .steam
│   │   └ root/config/uioverrides/movies/                                   # custom 'deck_startup.webm' startup movies
│   │   └ steam/tenfoot/resource/images/library/controller/binding_icons/   # user created virtual menu icons
│   └ homebrew                # only exists if you installed Decky Loader
└ run/media/mmcblk0p1         # microSD formatted through SteamOS
  └ steamapps                 # same layout as above in internal storage
```

# Deadzone calibration
The thumb sticks by default have a very big deadzone set, that is a zone where you start moving the stick but the system does not yet react to the movement at all. Only once you get over the deadzone limit, the console registers it as stick movement. This can lead to yanky behaviour and make controlling shooters and the desktop mouse hard to impossible.

There's a nice [guide on reddit](https://www.reddit.com/r/SteamDeck/comments/w2gos4/psa_optimize_your_deadzones/) explaining everything with pictures.

TL;DR: The default 8000 is **way** too high, you should be fine with 2000.

# Enter BIOS
- Shut down Steam Deck.
- Hold `Volume Up` + `Power` until you hear a chime.
- Select `Setup Utility` by using the d-pad and A or right trackpad + right trigger.

# Steam Deck not booting / bootloop
Put the device into "battery storage mode" as described in [this steamcommunity post](https://steamcommunity.com/app/1675200/discussions/0/3410930083331964510/#c3387291961142046601):
- Enter bios on power on (power + Vol+) with power supplier disconnected.
- Within the BIOS, use the D-Pad to navigate and the A button to select.
- Navigate to Setup Utility.
- Navigate to the Power menu.
- Select Battery storage mode.
- Select Yes to confirm.
- Your Steam Deck should now power down into storage mode.
- After this, connect power supplier and power on the deck.

# USB Port reset
It can happen that the USB port becomes unresponsive and neither charges nor docks. A reboot doesn't resolve this.

Fix: Hold the volume down button and the “…” at the same time until you feel a slight rumble.

Afterwards, the USB port should work as usual again.

# System repair
- Create boot media and boot it.
- Select `Terminal with repair tools`.
- Enter `sudo ~/tools/repair_device.sh chroot`.
- Now the file structure should be the exact same as on a live system and you can e.g. manipulate the ~/.local/share/Steam directory.

# Crash logging
- Add launch option `PROTON_LOG=1 %command%`. If you already have another launch option for the game in question, simply add `PROTON_LOG=1` before `%command%.
- Logs are stored in ~/steam-<gameID>.log

