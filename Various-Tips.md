# xdg-desktop-portal automatic fix

# SyncThing autostart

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