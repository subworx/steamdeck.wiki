This is an **extremely** incomplete list of games that do not support cloud saves.

The table shows `game name, savegame location Windows, savegame location Linux, ignore pattern` so you can setup [SyncThing](https://github.com/subworx/steamdeck/wiki/Essential-tools#file-transfer) to sync the save between the Deck and the PC install.

Of course you do not have to have the game installed on PC, if you want to sync the savegame nonetheless to have a backup in case the Deck breaks, just chose any PC directory as target and set that to `Receive only` on PC.

If the savegame is stored in the Windows registry, this is denoted by the value `Registry` in the Windows/Linux fields. It is possible to use the Wine registry editor to export these paths and import them on the other system, but I won't go into that in any way.
**Notable broken stuff **

One game is especially broken in a weird way: **Descenders**. It cloud syncs the registry entries which store progress properly. BUT it does not load/write these if the game is started in Steam Offline mode or without network connectivity.

**Castle of Illusion Starring Mickey Mouse** has cloud saves according to Steam, but they don't work for me at all. After exiting the game, there is no sync message, also no cloud save status displayed anywhere.

**The Secret of Monkey Island: Special Edition** (part 1 and 2) both sync the settings as well, without a possibility to turn that off. That means either you run the game on your desktop in 1280x800, or run the proper desktop resolution (say 1920x1080) and on the next sync the game will crash on Deck.

Other than that, Steam is weird. Game X has no cloud sync, it says on the store and library page. I install the game, and the second it starts downloading, next to the Install/Play button it suddenly shows "Cloud Status: Up to date". Yay...

- `<AppData>` is Windows-specific and refers to `C:\Users\YourUserName\AppData`.
- `<Compatdata>` is Linux-specific and refers to the Proton environments stored in `<Steamapps>/compatdata` or, expanded, `~/.local/share/Steam/steamapps/compatdata`.
  - From what I have seen so far, `compatdata` always is in the same physical location the game is installed to. Installed to internal = compatdata is in internal storage, installled to MicroSD = compatdata is on MicroSD.
- `<Steamapps>` refers to the library directories you defined, like the default `C:\Program Files (x86)\Steam\steamapps`, additional drives `F:\Steam\steamapps`, Linux default `~/.local/share/Steam/steamapps`, or MicroSD `/run/media/mmcblk0p1/steamapps`.
- `<Userdata>` refers to `C:\Program Files (x86)\Steam\userdata\YourNumericSteamID\NumericAppID\remote` or `~/.local/share/Steam/userdata/YourNumericSteamID`.
- `<Userhome>` refers to `C:\Users\YourUserName` or `~` or `/home/deck`.

The table is sorted by "Steam sorting" - leading "The" and "A" are ignored, so "A Plague Tale" is under "P" while "The Invisibile Hours" is under "I".

Jump to [#](#num) [A](#a) [B](#b) [C](#c) [D](#d) [E](#e) [F](#f) [G](#g) [H](#h) [I](#i) [J](#j) [K](#k) [L](#l) [M](#m) [N](#n) [O](#o) [P](#p) [Q](#q) [R](#r) [S](#s) [T](#t) [U](#u) [V](#v) [W](#w) [X](#x) [Y](#y) [Z](#z) 

| Game name | Windows | Linux | ignore pattern |
| --- | --- | --- | --- |
| <a name="num"></a>1... 2... 3... KICK IT! (Drop That Beat Like an Ugly Baby) |
| 10 Second Ninja X |
| 1000 Amps | `<Steamapps>\common\1000 Amps` | `<Steamapps>/common/1000 Amps` | `!save?`<br>`*` | 
| 10,000,000 |
| 12 is Better Than 6 |
| 7 Days to Die |
| 8-Bit Bayonetta |
| <a name="a"></a>AaAaAA!!! - A Reckless Disregard for Gravity |
| Actual Sunlight |
| Adventures of Pip |
| Agent A | Registry | Registry | |
| AI War: Fleet Command |
| Air Conflicts - Secret Wars |
| Alan Wake's American Nightmare |
| Alice: Madness Returns |
| Alien Breed 2: Assault |
| Alien Zombie Megadeath |
| Alpha Protocol |
| Altitude |
| Amnesia: The Dark Descent |
| Ampu-Tea |
| And Yet It Moves |
| Angvik |
| Anomaly Korea |
| Another Perspective |
| Antichamber |
| Aquanox |
| Aquanox 2 |
| Aquaria |
| Arcane Worlds |
| ArcaniA |
| Astro Tripper |
| Atom Zombie Smasher |
| Audiosurf |
| Auditorium  |
| Aura: Fate of the Ages |
| Avadon: The Black Fortress |
| AVSEQ |
| Aztaka |
| <a name="b"></name>Back to the Future Episodes |
| Bad Rats |
| The Ball |
| The Basement Collection |
| BEEP |
| Bejeweled 3 |
| Ben There, Dan That! |
| Beyond Good & Evil |
| The Binding of Isaac |
| BioShock |
| BioShock 2 |
| BlazBlue: Calamity Trigger |
| BlazBlue: Continuum Shift Extend |
| Bleed |
| Blockland |
| Bloo Kid 2 |
| Blood Omen 2: Legacy of Kain |
| The Book of Unwritten Tales |
| Botanicula |
| BRAINPIPE: A Plunge to Unhumanity |
| Breath of Death VII |
| Broforce |
| Broken Sword 1 |
| Broken Sword 3 |
| Brothers - A Tale of Two Sons |
| Bunch of Heroes |
| Burnout Paradise: The Ultimate Box |
| <a name="c"></a>Car Mechanic Simulator 2014 |
| Cargo! The quest for gravity |
| Cargo Commander |
| Carmageddon 2: Carpocalypse now |
| Carmageddon Max Pack |
| Carmageddon TDR 2000 |
| Caster |
| Castle of Illlusion | `<Userdata>\227600\remote` | `<Userdata>/227600/remote` | |
| Cave Story+ |
| Cave Story's Secret Santa |
| Ceville |
| Chantelise |
| Chaos Domain |
| Chime |
| Chronicles of a Dark Lord: Episode 1 |
| Cibele |
| Circuits |
| Cities in Motion 2 |
| Cogs |
| Coming Out On Top | `<AppData>\Roaming\renpy\Coming-Out-On-Top` | `<Compatdata>/642090/pfx/drive_c/users/steamuser/AppData/Roaming/RenPy/Coming-Out-On-Top` | `persistent` |
| Command and Conquer: Red Alert 3 - Uprising |
| Commando Jack |
| Commandos: Behind Enemy Lines |
| Commandos: Beyond the Call of Duty |
| Commandos 2: Men of Courage |
| Commandos 3: Destination Berlin |
| Condemned: Criminal Origins |
| Containment: The Zombie Puzzler |
| Cosmic Trip |
| Crayon Physics Deluxe | 
| Critical Mass |
| Crusader Kings II |
| Crysis 2 Maximum Edition |
| Cthulhu Saves the World |
| <a name="d"></a>Dangerous High School Girls in Trouble! |
| Dark Fall 1: The Journal |
| Dark Fall 2: Lights Out |
| Dark Messiah of Might & Magic: Single Player |
| Dark Scavenger | 
| DARK SOULS: Prepare to Die Edition |
| DARK SOULS II: Scholar of the First Sin |
| DARK SOULS III |
| DARK SOULS: REMASTERED |
| Dark Void Zero |
| The Darkness II |
| Data Jammers: FastForward |
| Dead Bits | 
| Dead Pixels |
| Dead Space 2 |
| DEFCON |
| Defense Grid: The Awakening |
| Defy Gravity |
| Deiland |
| Delete |
| Delve Deeper |
| Dephts of Peril |
| Descent: Underground | 
| The Desolate Hope |
| Deus Ex: Game of the Year Edition | 
| Deus Ex: Invisible War |
| Deus Ex: Human Revolution - The Missing Link |
| Disc Jam |
| Disciples II: Rise of the Elves |
| Distrain: Deluxe Edition |
| DLC Quest |
| Doc Clock: The Toasted Sandwich of Time |
| Doki Doki Literature Club |
| DOOM 3: BFG Edition |
| Dragon Age: Origins |
| Dragon Age: Origins - Ultimate Edition |
| Drakensang |
| Driftmoon |
| Dropsy | 
| Duke Nukem: Manhattan Project |
| Dungeon Hearts | 
| Dungeon Siege 2 |
| Dungeon Siege III |
| Dungeons - The Dark Lord |
| Dungeons of Dredmor |
| Dwarfs!? |
| <a name="e"></a>Earh 2160 |
| Eets |
| Element4l |
| Elite Dangerous |
| Escape Goat |
| Eschalon: Book 1 |
| Eschalon: Book 2 |
| Eufloria |
| Eufloria HD |
| Eversion |
| Evil Genius |
| EvilQuest |
| Evopollution |
| The Expendabros |
| Explodemon |
| <a name="f"></a>Fable - The Lost Chapters |
| Fable III |
| Faeria |
| Fallout III - Game of the Year Edition |
| Fallout: New Vegas |
| Fancy Skulls |
| F.E.A.R. |
| F.E.A.R.: Extraction Point |
| F.E.A.R.: Perseus Mandate |
| F.E.A.R. 2: Project Origin |
| Final Fantasy VII |
| Fingered |
| A Fistful of Gun |
| FLASHOUT 3D: Enhanced Edition |
| FlatOut |
| FlatOut 2 |
| Flight of the Icarus |
| Floating Point |
| Fluffy Horde |
| FLY'N |
| Fractal: Make Blooms Not War |
| Fractured Space |
| Fragmental |
| Frozen Synapse |
| Future Wars |
| <a name="g"></a>Galactic Civilizations II: Ultimate Edition |
| Gateways |
| Geneshift |
| Gish |
| Gods Will Be Watching |
| Golden Axed: A Cancelled Prototype |
| Gothic 1 Classic |
| Gothic II: Gold Classic |
| Grand Theft Auto III |
| Grand Theft Auto IV: The Complete Edition |
| Grand Theft Auto: San Andreas |
| Grand Theft Auto V |
| Grand Theft Auto: Vice City |
| Gratuitous Space Battles |
| Greed: Black Border |
| GRID |
| GridRunner Revolution |
| Grotesque Tactics: Evil Heroes |
| The Guild II |
| Gunman Clive |
| <a name="h"></a>Hack, Slash, Loot |
| Hacker Evolution | 
| Hacker Evolution - Untold |
| Hacker Evolution Duality |
| Hammerfight | 
| Hammerwatch |
| Hard Reset |
| Harvest: Massive Encounter |
| Headsnatchers |
| Her Story |
| Home |
| Horizon Shift |
| Hyper Light Drifter | 
| <a name="i"></a>iBomber Defense Pacific |
| INMOST | 
| Insanely Twisted Shadow Planet |
| Inside a Star-filled Sky |
| Insurgency |
| The Invisible Hours |
| Ionball 2: Ionstorm |
| Iron Snout |
| <a name="j"></a>Jack Keane 2 - The Fire Within |
| Jagged Alliance Gold |
| Jamestown |
| Jazzpunk: Director's Cut |
| Jet Set Radio |
| The Journey Down: Chapter One |
| Journey to the Savage Planet | `<AppData>\Local\Towers\Saved\SaveGames` | `<Compatdata>/973810/pfx/drive_c/users/steamuser/AppData/Local/Towers/Saved/SaveGames` | |
| Just Cause |
| Just Cause 3 |
| <a name="k"></a>KAMI |
| Karateka |
| Keep Talking and Nobody Explodes |
| Kentucky Route Zero | `<Userhome>\Documents\KentuckyRouteZero` | `<Userhome>/Documents/KentuckyRouteZero` | `settings.krz` |
| KEO |
| Killing Floor |
| King Arthur's Gold |
| Knights and Merchants |
| Knights of Pen and Paper +1 |
| Knights of Pen and Paper 2 |
| <a name="l"></a>Lara Croft and the Temple of Osiris |
| Legacy of Kain: Soul Reaver |
| Legacy of Kain: Soul Reaver 2 |
| Legend of Dungeon |
| Legend of Grimrock 1 | 
| The LEGO NINJAGO Movie Video Game |
| Lilly Looking Through |
| Lineway |
| Litil Divil |
| The Longest Journey |
| Lugaru HD |
| Lume |
| Lumino City | `<AppData>\Roaming\com.stateofplaygames.LuminoCity\Local Store` | `<Compatdata>/205020/pfx/drive_c/users/steamuser/AppData/Roaming/com.stateofplaygames.LuminoCity/Local Store` | `?SharedObjects` |
| Lunar Flight |
| Lunnye Devitsy |
| <a name="m"></a>Mafia |
| Mafia II (Classic) |
| Mafia II: Definitive Edition |
| Magicka |
| Magicmaker |
| Making History: The Calm & The Storm |
| Man in a Maze: Deathmatch |
| Mass Effect (2007) |
| Mass Effect 2 (2010) |
| Max and the Magic Marker |
| Mechanic Escape |
| Memories of a Vagabond |
| Men of War: Assault Squad | 
| Metal Drift |
| Mind Spheres |
| MirrorMoon EP |
| Mirror's Edge |
| Monday Night Combat |
| Monkey Island 2: Special Edition<br>**Disable Steam Cloud** | `<AppData>\Roaming\LucasArts\Monkey Island 2 Special Edition` | `<CompatData>/32460/pfx/drive_c/users/steamuser/AppData/Roaming/LucasArts/Monkey Island 2 Special Edition` | `Settings.ini`<br>`steam_autocloud.vdf` |
| Monsti |
| Morphblade |
| Mortal Kombat Kollection |
| Mount Your Friends |
| Mr. Shifty | 
| Multiwinia |
| Murderous Pursuits |
| Mutant Storm Reloaded |
| My Memory of Us |
| <a name="n"></a>NaissanceE |
| Neverwinter Nights: Enhanced Edition |
| Neverwinter Nights 2: Platinum |
| A New Beginning - Final Cut | 
| Ni no Kuni II: Revenant Kingdom |
| Nikopol: Secrets of the Immortals |
| Nidhogg |
| Nidhogg 2 |
| Nier Replicant ver 1.22...|
| NightSky |
| Noct |
| Normality |
| NOT A HERO |
| Nubarron: The adventure of an unlucky gnome |
| <a name="o"></a>Oddworld: Abe's Exoddus |
| Oddworld: Abe's Oddysee |
| Offspring Fling! |
| Old Man's Journey |
| OlliOlli |
| OlliOlli2: Welcome to Olliwood |
| OMORI |
| On the Rain-Slick Precipice of Darkness, Episode 1 |
| On the Rain-Slick Precipice of Darkness, Episode 2 |
| One Drop Bot |
| One Finger Death Punch | `<Userhome>\Documents\SavedGames\One Finger Death Punch\Game_Save` | `<Compatdata`>/264200/pfx/drive_c/users/steamuser/Documents/SavedGames/One Finger Death Punch/Game_Save` | |
| Osmos |
| <a name="p"></a>PAC-MAN CHAMPIONSHIP EDITION 2 |
| Painkilller Overdose |
| Painkiller: Redemption |
| Painkiller: Recurring Evil |
| Pan-Pan |
| Paper Monsters Recut |
| Paper Wizards |
| The Path |
| Peggle Deluxe |
| Peggle Nights |
| Penumbra: Overture | 
| Perfection |
| Pesterquest |
| Pid |
| Pineapple Smash Crew |
| Plain Sight |
| The Plan |
| Planetary Annihilation |
| Plants vs. Zombies: Game of the Year |
| Please, Don't Touch Anything |
| Plunge |
| Poker Night at the Inventory |
| POLE |
| Pony Island |
| Poof |
| POSTAL |
| Press Any Button |
| Prey |
| Prince of Persia |
| Prince of Persia: The Sands of Time |
| Prince of Persia: Warrior Within |
| Prince of Persia: The Two Thrones |
| Project Night |
| Proteus |
| Pulstar |
| Puzzle Agent |
| Puzzle Agent 2 |
| Puzzle Bots |
| <a name="q"></a>The Quarry |
| QuestRun |
| <a name="r"></a>Radium |
| Ravensword: Shadowlands |
| Rayman Legends |
| Razor2: Hidden Skies |
| Realms of the Haunting |
| Receiver |
| Recettear: An Item Shop's Tale |
| Relic Hunters Zero: Remix |
| Renegae Ops |
| Reprisal Universe |
| Reus |
| Rex Rocket |
| Rhythm Destruction | 
| Risen 2 - Dark Waters |
| Risk of Rain |
| RoboBlitz |
| Roguelands |
| RONIN |
| Run or Die |
| <a name="s"></a>Sacred 2 Gold |
| Sacred Citadel |
| Sam & Max episodes 1-5 | 
| Samorost 1 | 
| Samorost 2 | 
| Scratches: Director's Cut |
| Secret World Legends |
| The Secret of Monkey Island: Special Edition<br>**Disable Steam Cloud** | `<AppData>\Roaming\LucasArts\The Secret of Monkey Island Special Edition` | `<CompatData>/32360/pfx/drive_c/users/steamuser/AppData/Roaming/LucasArts/The Secret of Monkey Island Special Edition` | `Settings.ini`<br>`steam_autocloud.vdf` |
| Secrets of Rætikon |
| Shadowgrounds |
| Shadowgrounds: Survivor |
| Shadwen |
| Shipwreck |
| Sid Meier's Civilization VI |
| Sim City 4 Deluxe |
| The Sims 3 |
| Sir, You Are Being Hunted |
| Slam Bolt Scrappers |
| Sleeping Dogs |
| Space Giraffe |
| Starbound |
| Staxel |
| Steel Storm: Burning Retribution |
| Stick Fight: The Game |
| The Swapper |
| Sword Legacy Omen |
| SYNTHETIK |
| System Shock 2 |
| System Shock: Classic |
| System Shock: Enhanced Edition |
| <a name="t"></a> Thomas Was Alone |
| Ticket to Ride |
| Time Gentlemen, Please! |
| Titan Quest |
| Titan Souls |
| To the Core |
| Total War: SHOGUN 2 |
| TrackMania2 Stadium |
| Trapped Dead |
| TRAUMA |
| Tricky Towers |
| Tropico 4 |
| Turbo Pug DX |
| Twin Sector |
| Two Worlds: Epic Edition |
| <a name="u"></a> UFO: Afterlight |
| Ultimate Epic Battle Simulator |
| The Uncertain: Last Quiet Day |
| UnderRail |
| Undertale |
| Unmechanical | 
| UNSIGHTED |
| Uplink |
| <a name="v"></a>Vampire: The Masquerade - Bloodlines |
| Vangers |
| Vertical Drop Heroes HD |
| Vertiginous Golf |
| Vessel |
| Viking: Battle for Asgard |
| The Void |
| VVVVVV |
| <a name="w"></a>Wake |
| The Walking Dead |
| The Walking Dead: Season Two |
| Wallace & Gromit Episodes 1-4 |
| Warhammer 40,000: Space Marine - Anniversary Edition |
| Wasteland Angel |
| Way to Go! |
| Weird Worlds: Return to Infinite Space |
| When Ski Lifts Go Wrong |
| Will Glow the Wisp |
| Wimp: Who Stole My Pants? |
| Windosill |
| Wings of Vi |
| The Witch's Yarn |
| The Wolf Among Us |
| The Wonderful End of the World |
| Woodle Tree Adventures |
| Worms |
| Worms Blast |
| Worms Crazy Golf |
| <a name="x"></a>X-COM: UFO Defense |
| Xenonauts |
| <a name="y"></a>Youropa |
| <a name="z"></a>Zombie Shooter| 
| Zombie Shooter 2 |
