This is an **extremely** incomplete list of games that do not support cloud saves.

The table shows `game name, savegame location Windows, savegame location Linux, ignore pattern` so you can setup [SyncThing](https://github.com/subworx/steamdeck/wiki/Essential-tools#file-transfer) to sync the save between the Deck and the PC install.

Of course you do not have to have the game installed on PC, if you want to sync the savegame nonetheless to have a backup in case the Deck breaks, just chose any PC directory as target and set that to `Receive only` on PC.

If the savegame is stored in the Windows registry, this is denoted by the value `Registry` in the Windows/Linux fields. It is possible to use the Wine registry editor to export these paths and import them on the other system, but I won't go into that in any way.

One game is especially broken in a weird way: **Descenders**. It cloud syncs the registry entries which store progress properly. BUT it does not load/write these if the game is started in Steam Offline mode or without network connectivity.

- `<AppData>` is Windows-specific and refers to `C:\Users\YourUserName\AppData`.
- `<Compatdata>` is Linux-specific and refers to the Proton environments stored in `<Steamapps>/compatdata` or, expanded, `~/.local/share/Steam/steamapps/compatdata`.
  - From what I have seen so far, `compatdata` always is in the same physical location the game is installed to. Installed to internal = compatdata is in internal storage, installled to MicroSD = compatdata is on MicroSD.
- `<Steamapps>` refers to the library directories you defined, like the default `C:\Program Files (x86)\Steam\steamapps`, additional drives `F:\Steam\steamapps`, Linux default `~/.local/share/Steam/steamapps`, or MicroSD `/run/media/mmcblk0p1/steamapps`.
- `<Userdata>` refers to `C:\Program Files (x86)\Steam\userdata\YourNumericSteamID\NumericAppID\remote` or `~/.local/share/Steam/userdata/YourNumericSteamID`.
- `<Userhome>` refers to `C:\Users\YourUserName` or `~` or `/home/deck`.

| Game name | Windows | Linux | ignore pattern |
| --- | --- | --- | --- |
| 1000 Amps | `<Steamapps>\common\1000 Amps` |  | `!save?`<br>`*` | 
| Agent A | Registry | Registry | |
| Castle of Illlusion | `<Userdata>\227600\remote` | |
| Coming Out On Top | `<AppData>\Roaming\renpy\Coming-Out-On-Top` | | `persistent` |
| Dropsy | 
| Inmost | 
| Journey to the Savage Planet | `<AppData>\Local\Towers\Saved\SaveGames` | | |
| Kentucky Route Zero | `<Userhome>\Documents\KentuckyRouteZero` | `<Userhome>\Documents\KentuckyRouteZero` | `settings.krz` |
| Legend of Grimrock 1 | 
| Lumino City | `<AppData>\Roaming\com.stateofplaygames.LuminoCity\Local Store` | | `?SharedObjects` |
| Mr. Shifty | 
| One Finger Death Punch | `<Userhome>\Documents\SavedGames\One Finger Death Punch\Game_Save` | | |
| Sam & Max episodes 1-5 | 
| Samorost 1+2 | 
| Unmechanical | 