# xdg-desktop-portal automatic fix
Currently there's a bug in SteamOS that often breaks non-Flatpak applications calling another application, like yuzu's "Open yuzu folder" does plain nothing instead of opening Dolphin.

(Note: Flatpak apps are currently known broken due to a missing xdg-desktop-portal module that either needs to be manually reinstalled through pacman after every OS update, or until Valve adds that module to the base image.)

This can be temporarily fixed once by opening a Konsole window and typing `systemctl restart --user xdg-desktop-portal`.

A longer lasting workaround, until Valve finally fixes all of this, is an autostart entry.

Create a new file `/home/deck/.config/autostart/xdg-desktop-portal.desktop` with following contents:
```
[Desktop Entry]
Categories=
Comment=Fix xdg-desktop-portal bug
Exec=systemctl restart --user xdg-desktop-portal
Icon=
Name=xdg-desktop-portal fix
StartupNotify=false
Terminal=false
Type=Application
```

# SyncThing autostart
Taken from [reddit](https://www.reddit.com/r/SteamDeck/comments/vocyi5/start_syncthing_automatically_on_steamdeck_even/).

After following these steps, during boot up you may see a browser window with a credential popup. This will vanish after a few seconds, you do not need to interact with it in any way.

- Stop all running instances of SyncThing, including the tray icon, by selecting to Stop Service.
- Create a new file `/home/deck/.config/systemd/user/syncthing.service`. File contents:
  ```
  [Unit]
  Description=Syncthing
  
  [Service]
  Type=simple
  ExecStart=flatpak run --command=syncthing me.kozec.syncthingtk
  Restart=on-failure
  RestartSec=1
  SuccessExitStatus=3 4
  
  [Install]
  WantedBy=default.target
  ```
- Open Konsole.
- Set SyncThing GTKs port 8080 to the SyncThing regular port 8384 instead to stop it from clashing with CEF Remote Debugging:<br>`sed -i 's/<address>127\.0\.0\.1:8080<\/address>/<address>127.0.0.1:8384<\/address>/' ~/.var/app/me.kozec.syncthingtk/config/syncthing/config.xml`
- Run these commands to enable and start SyncThing automatically even in Gaming mode:
  ```
  systemctl --user enable syncthing
  systemctl --user start syncthing
  ```
- To disable SyncThing for the future, run these commands:
  ```
  systemctl --user stop syncthing
  systemctl --user disable syncthing
  ```

# 8 GB Swap
Swap (pagefile on Windows) by default is set to 1 GB. Some games can profit from improving this to 4 or even 8 GB.

Run the following commands in a `Konsole` window to change swap size. No reboot required, survives OS updates, can be undone by running the exact same commands while changing `count=8` back to `count=1`. Note that the text following `#` is a comment and does **not** need to be typed.

```
sudo steamos-readonly disable               # enter your password; disables system write protection
cd /home
swapoff -a                                  # stop swap
dd if=/dev/zero of=swapfile bs=1G count=8   # write 8x 1GB chunks of zeroes to /home/swapfile
mkswap swapfile                             # turn the file into usable swap storage
swapon swapfile                             # actually activate the swap
steamos-readonly enable                     # re-enable system write protection
```

# "Return to Gaming Mode" shortcut
You can drag it to the bottom panel next to the other icons so you don't have to always minimize the desktop to find it.

If the icon is missing from your desktop for whatever reason, create a new file in any text editor and name it `~/Desktop/Return.desktop`.

File contents:

```
[Desktop Entry]
Name=Return to Gaming Mode
Exec=qdbus org.kde.Shutdown /Shutdown org.kde.Shutdown.logout
Icon=steamdeck-gaming-return
Terminal=false
Type=Application
StartupNotify=false
```

# Move Screenshot location
By default, screenshots are buried somewhere in the directory structure (have to look up where, I already changed it).
- Create a directory in a new, better to find location like `~/Desktop/Screenshots` or `~/Pictures/Screenshots` or whatever suits you.
- In Desktop mode, open the Steam client.
- Menu Steam -> Settings -> In-Game. Click the button "Screenshot Folder" and navigate to the directory you just created.

# Start KDE Plasma from Gaming mode
Thanks to [reddit](https://old.reddit.com/r/SteamDeck/comments/uddyat/desktop_mode_within_gaming_mode/)

- In Desktop mode, create a new file in your home directory with the extension `.sh`. I'll call it `start_plasma.sh`.<br>
  File contents:
  ```
  #!/bin/sh
  unset LD_PRELOAD

  rm -rf /tmp/desktop-mode
  mkdir -p /tmp/desktop-mode
  cat > /tmp/desktop-mode/kwin_wayland_wrapper << EOF
  #!/bin/sh
  $(which kwin_wayland_wrapper) --no-lockscreen --width 1280 --height 800 --x11-display $DISPLAY \$@
  EOF
  chmod +x /tmp/desktop-mode/kwin_wayland_wrapper
  
  kwriteconfig5 --file startkderc --group General --key systemdBoot false
  PATH=/tmp/desktop-mode:$PATH startplasma-wayland
  kwriteconfig5 --file startkderc --group General --key systemdBoot --delete
  ```
- Make the file executable (`chmod +x start_plasma.sh` in Konsole, right-click, Properties, Permissions in KDE).
- Open Steam in Desktop mode, Add a non-Steam game. Select "All Files" from the file type dropdown, then look for `start_plasma.sh` and select that.
- Search your library for `plasma`, right-click the new entry and select Properties. Rename it to `KDE Plasma`.
- If you have setup [SGDBoop](https://github.com/subworx/steamdeck/wiki/Essential-tools#miscellaneous), open your Browser, navigate to [steamgriddb.com](https://www.steamgriddb.com/game/5326190) and add the icons you like. (I chose the set by CarJem Generations.)
- After booting into Game mode, go to the controller configuration for KDE Plasma and set it up with mouse/keyboard functions just like your regular Desktop mode setup.

Drawback: I have not yet found out how to properly exit that desktop-in-Gaming mode without forcefully killing the task via Steam button menu.

# Downgrading a Flatpak app

Find the commit (version) you want to downgrade to: 

`flatpak remote-info --log flathub com.yourpackage.name` . 

The list might be very long and the entry you look for will usually be the second from top. 

Then you deploy the commit:

`sudo flatpak update --commit=yourCommitNumber com.yourpackage.name` .

Example: 
```
sudo flatpak update \
  --commit=ec07ad6c54e803d1428e5580426a41315e50a14376af033458e7a65bfb2b64f0 \
  org.gnome.Recipes
```

The backslashes `\` serve to continue the command on the next line. You can also type the whole command into one line and omit the `\`.

# Enlarge UMA Frame buffer Size
This might fix stuttering in some games by reserving a greater amount of RAM as VRAM.
- Shut down Steam Deck.
- Enter the BIOS by holding `Volume Up` + `Power` until you hear a chime.
- Select `Setup Utility` by using the d-pad and A or right trackpad + right trigger.
- Open the tab `Advanced`, find `UMA Frame buffer Size`. Default is 1G. Change this to 2G or 4G.
- Press the `View` button (above d-pad and left stick) to save and exit, confirm with Yes.

# Temporary fix for 7300 RPM fan bursts

https://www.reddit.com/r/SteamDeck/comments/yc4md2/fix_for_unexpected_7300rpm_fan_bursts_in_latest/

# Asynchronous shader processing
DXVK Async is integrated in ProtonGE and can be installed manually [reddit link](https://old.reddit.com/r/SteamDeck/comments/vvu2kf/guide_how_to_drastically_reduce_shader_caching/) for other games.

Change the game's launch option to `DXVK_ASYNC=1 %command%` to enable.