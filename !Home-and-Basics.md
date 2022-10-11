# Intro

Welcome to my Steam Deck Wiki!

Here I'm collecting hints, tips, links and stuff regarding the Valve Steam Deck.

To contribute, check the [project README](https://github.com/subworx/steamdeck).

This info is a mix of /r/SteamDeck, gamingonlinux.com, steamdeckhq.com, and other random websites I currently don't remember.

# Set a password

Quite some stuff here requires root/sudo (superuser do) permissions to change something in the system, which requires setting a password for your deck user.
- Switch to Desktop mode.
- Search the Applications menu for `Konsole` and open that.
- Type `passwd`. A prompt to enter your new password shows up. 
- Type (and memorize!) whatever you want. You will **not** see any kind of output like `*` or whatever, the line will stay blank all the time. After typing the password and hitting return, a Confirm password prompt will appear, so do that.
- You're all set.

# Remote access via SSH

Using ssh/puTTY to connect to the Deck with a command line can be quite nice for doing tasks without leaving game mode, e.g. moving files around or getting temperature sensor readings while playing.
- Switch to Desktop mode.
- Search the Applications menu for `Konsole` and open that.
- `sudo systemctl enable sshd` - enter the password you set before
- `sudo systemctl start sshd` - no password required here as `sudo` caches access for a while.
- Now from your computer, use ssh or puTTY to connect to the Deck's IP on port 22. Login as user `deck`, use the password you set before.