All of this happens in **Desktop mode**, of course.

For a handful of games, there are Linux native tools, like Scarab for Hollow Knight, hephaestus/modmanager (run hephaestus first) for Hades. They should work properly without additional setup.

Generally, adhere to the instructions coming with the mod, like file locations or other usage hints.

# Direct file replacement
- Open Steam, select your game. Right-click it, Manage, Browse local files.
  - Alternatively, open Dolphin and navigate to `/home/deck/.local/share/Steam/steamapps/common` and find the game directory there.
- Copy the mod files to the correct location for your game and overwrite existing files if asked.

The mods should work as usual then if no DLL is involved.

# Mod Loaders/tools
Some mods patch the executable and many mod loaders only need to run once to setup everything if you found your final mod configuration. Here's how to run them.

- Copy the mod loader to the appropriate location (game directory (see above) especially for patchers, or a directory in your home directory, or wherever the instructions coming with the tool say).
- Bottles from Discover store turned out to be the easiest way for me to launch the mod loader/tool. Launch Bottles and open the bottle for the game you want to mod.
- Install Bottles and Flatseal from Discover.
- Start Flatseal, select Bottles. Scroll down and select "All user files".
  - If you have a MicroSD installed, enter into the text box below "All user files" the value `/run/media/mmcblk0p1`.
- Start Bottles, go to Preferences, scroll down to Integrations and select "Steam Proton Prefixes".
- After restarting Bottles, your installed games should show up as Bottles on the "Your Bottles" page in a "Steam Proton" section.
- Confirm the "Missing runner" message, we don't care.
- Click the big blue button Run Executable..., navigate to the mod loader or patcher and click Run. The tool should now run as usual.
- Alternatively, [SteamTinkerLaunch](https://github.com/frostworx/steamtinkerlaunch) allows running a command inside the Proton prefix as well.

Depending on the game's modding mechanism, the next step may be required in addition.

# DLL Loaders
Several games initiate mod loading by adding a DLL (usually dinput8, d3dsomething) into the game directory, basing on the fact that Windows first loads DLLs in the same directory as the executable, then the ones in the system. Wine does not do this by default. Instead we have to tell Wine/Proton to override the builtin DLL with the "native" one we provide.

Easier way, thanks to /u/majinavelli: Add a launch option to the game, with the same capitalization as here:

`WINEDLLOVERRIDES="dinput8=n,b" %command%` , replace dinput8 with the DLL you want to load. 

For multiple DLLs, place them all there: `WINEDLLOVERRIDES="dinput8,d3d9=n,b" %command%` to load both dinput8.dll and d3d9.dll.

More complicated way: Edit the Proton Prefix.
- ~~Launch Bottles and open the bottle for the game in question.~~
- ~~Open 'Legacy Wine Tools', then 'Configuration'. An old style Windows dialog opens.~~
- ~~On the first tab 'Applications', click 'Add application'. Navigate to `Z:\home\deck\\.local\share\Steam\steamapps\common\<Game name>` and select the game executable, confirm with OK.~~
  - ~~The `.local` directory will not be visible in the file browser. Navigate to `Z:\home\deck`, then manually type `.local` into the file name box and hit Enter, then continue navigating. Or type the whole path out :P~~
  - ~~Replace <Game name> with the directory where your game is located.~~
- ~~Back in the Application list, make sure the executable you just added is selected.~~
- ~~Below the 'Add application' button is a 'Windows Version' selector, set it to Windows 10 for most games.~~
- ~~Open the second tab 'Libraries'.~~
- ~~In the dropdown 'New override for library', select the name of the DLL you want to add, eg. 'dinput8', and click Add. It will appear in the list and should say (native, builtin) next to the name. Confirm with OK until you are back in the Bottles UI.~~
  - native is the one you provide, while builtin is the one Wine offers.

Now try launching the game and the mods should load properly.

~~I first tried this with Protontricks, but always received some cabextract error, so I chose this route instead which worked perfectly for Yakuza: Like A Dragon: Copy all mods and the loader to the game directory, Run Executable to run the mod loader/compiler, and add the included DLL to the overrides.~~