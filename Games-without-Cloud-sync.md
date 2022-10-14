This is an **extremely** incomplete list of games that do not support cloud saves.

The table shows `game name, savegame location Windows, savegame location Linux, ignore pattern` so you can setup [SyncThing](https://github.com/subworx/steamdeck/wiki/Essential-tools#file-transfer) to sync the save between the Deck and the PC install.

Of course you do not have to have the game installed on PC, if you want to sync the savegame nonetheless to have a backup in case the Deck breaks, just chose any PC directory as target and set that to `Receive only` on PC.

If the savegame is stored in the Windows registry, this is denoted by the value `Registry` in the Windows/Linux fields. It is possible to use the Wine registry editor to export these paths and import them on the other system, but I won't go into that in any way.

One game is especially broken in a weird way: **Descenders**. It cloud syncs the registry entries which store progress properly. BUT it does not load/write these if the game is started in Steam Offline mode or without network connectivity.

Castle of Illusion Starring Mickey Mouse has cloud saves according to Steam, but they don't work for me at all. After exiting the game, there is no sync message, also no cloud save status displayed anywhere.

- `<AppData>` is Windows-specific and refers to `C:\Users\YourUserName\AppData`.
- `<Compatdata>` is Linux-specific and refers to the Proton environments stored in `<Steamapps>/compatdata` or, expanded, `~/.local/share/Steam/steamapps/compatdata`.
  - From what I have seen so far, `compatdata` always is in the same physical location the game is installed to. Installed to internal = compatdata is in internal storage, installled to MicroSD = compatdata is on MicroSD.
- `<Steamapps>` refers to the library directories you defined, like the default `C:\Program Files (x86)\Steam\steamapps`, additional drives `F:\Steam\steamapps`, Linux default `~/.local/share/Steam/steamapps`, or MicroSD `/run/media/mmcblk0p1/steamapps`.
- `<Userdata>` refers to `C:\Program Files (x86)\Steam\userdata\YourNumericSteamID\NumericAppID\remote` or `~/.local/share/Steam/userdata/YourNumericSteamID`.
- `<Userhome>` refers to `C:\Users\YourUserName` or `~` or `/home/deck`.

The table is sorted by "Steam sorting" - leading "The" and "A" are ignored, so "A Plague Tale" is under "P" while "The Invisibile Hours" is under "I".

| Game name | Windows | Linux | ignore pattern |
| --- | --- | --- | --- |
| 1... 2... 3... KICK IT! (Drop That Beat Like an Ugly Baby) |
| 10 Second Ninja X |
| 1000 Amps | `<Steamapps>\common\1000 Amps` |  | `!save?`<br>`*` | 
| 10,000,000 |
| 12 is Better Than 6 |
| 8-Bit Bayonetta |
| AaAaAA!!! - A Reckless Disregard for Gravity |
| Actual Sunlight |
| Adventures of Pip |
| Agent A | Registry | Registry | |
| AI War: Fleet Command |
| Air Conflicts - Secret Wars |
| And Yet It Moves |
| Aquaria |
| Avadon: The Black Fortress |
| BEEP |
| Bejeweled 3 |
| Blockland |
| Bloo Kid 2 |
| Botanicula |
| Burnout Paradise: The Ultimate Box |
| Castle of Illlusion | `<Userdata>\227600\remote` | |
| Cave Story+ |
| Ceville |
| Cibele |
| Circuits |
| Coming Out On Top | `<AppData>\Roaming\renpy\Coming-Out-On-Top` | | `persistent` |
| Command and Conquer: Red Alert 3 - Uprising |
| Crayon Physics Deluxe | 
| Crysis 2 Maximum Edition |
| Dark Scavenger | 
| Dead Space 2 |
| DEFCON |
| Delve Deeper |
| Dragon Age: Origins |
| Drakensang |
| Dropsy | 
| Dungeons - The Dark Lord |
| Dungeons of Dredmor |
| Dwarfs!? |
| Earh 2160 |
| Element4l |
| Elite Dangerous |
| Eschalon: Book 1 |
| Eschalon: Book 2 |
| Eversion |
| Evil Genius |
| Fancy Skulls |
| A Fistful of Gun |
| Flight of the Icarus |
| Frozen Synapse |
| Gish |
| Gods Will Be Watching |
| Gratuitous Space Battles |
| Hammerfight | 
| Her Story |
| Hyper Light Drifter | 
| iBomber Defense Pacific |
| INMOST | 
| The Invisible Hours |
| Journey to the Savage Planet | `<AppData>\Local\Towers\Saved\SaveGames` | | |
| Karateka |
| Kentucky Route Zero | `<Userhome>\Documents\KentuckyRouteZero` | `<Userhome>\Documents\KentuckyRouteZero` | `settings.krz` |
| Knights of Pen and Paper +1 |
| Knights of Pen and Paper 2 |
| The Legend of Grimrock 1 | 
| Lilly Looking Through |
| Lugaru HD |
| Lumino City | `<AppData>\Roaming\com.stateofplaygames.LuminoCity\Local Store` | | `?SharedObjects` |
| Mass Effect 2 (2010) |
| Men of War: Assault Squad | 
| MirrorMoon EP |
| Mr. Shifty | 
| Multiwinia |
| My Memory of Us |
| A New Beginning - Final Cut | 
| Nikopol: Secrets of the Immortals |
| Noct |
| NOT A HERO |
| Offspring Fling! |
| Old Man's Journey |
| OlliOlli2: Welcome to Olliwood |
| On the Rain-Slick Precipice of Darkness, Episode 1 |
| On the Rain-Slick Precipice of Darkness, Episode 2 |
| One Finger Death Punch | `<Userhome>\Documents\SavedGames\One Finger Death Punch\Game_Save` | | |
| Osmos |
| Paper Monsters Recut |
| Penumbra: Overture | 
| Pesterquest |
| Plain Sight |
| Planetary Annihilation |
| Plunge |
| Pulstar |
| Proteus |
| Ravensword: Shadowlands |
| Receiver |
| Red Dead Redemption II |
| RoboBlitz |
| RONIN |
| Sam & Max episodes 1-5 | 
| Samorost 1 | 
| Samorost 2 | 
| Scratches: Director's Cut |
| Secret World Legends |
| Secrets of Rætikon |
| Shadowgrounds |
| Shadowgrounds: Survivor |
| Shipwreck |
| Sir, You Are Being Hunted |
| Slam Bolt Scrappers |
| Space Giraffe |
| Steel Storm: Burning Retribution |
| The Swapper |
| System Shock 2 |
| System Shock: Classic |
| System Shock: Enhanced Edition |
| Titan Souls |
| TrackMania2 Stadium |
| Trauma |
| Two Worlds: Epic Edition |
| UnderRail |
| Uplink |
| Unmechanical | 
| Vangers |
| VVVVVV |
| Wasteland Angel |
| When Ski Lifts Go Wrong |
| Windosill |
| Xenonauts |
| Yakuza Like A Dragon |
| Youropa |
