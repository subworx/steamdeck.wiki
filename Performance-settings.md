# General Info
Per game performance settings are stored in `~/.local/share/Steam/config/config.vdf` which actually is JSON.

In the section `InstallConfigStore/Software/Valve/Steam/Perf/GameProfiles/App/`, each installed game and non-Steam app is listed by their AppID.

Example:

```
    "115800"
    {
      "0"
      {
        "0"  "08c801103c180020002803300138dc0b40044805500058016000683c70017802800105"
      }
    }
```

On my Steam Deck, most games have this 70 character format, starting with `08`. For a few games (some demos I played and uninstalled, but also e.g. Sunset Overdrive), it instead is shorter (60 characters - `102818002000300138dc0b40044805500058006000683c70017801800105`), I can see a few identical things (like `3c` for 60 fps or Refresh Rate). No idea what's up with that. After starting the game and changing a setting, it instead turned into a 66 character string (`08c00c103c18002000300138dc0b40044805500058006000683c70017801800105`). After also enabling TDP control and changing the Watts, the string now holds the whole 70 characters.

I'm at a loss what to make of this, but my guess is that you can overwrite pretty much any game's settings with the 70 character string. If it's borked, either "Reset to Defaults" in the performance tool in-game, or delete the set of lines for the broken game.

# Analysis
Anyway, let's take apart what we can. More knowledge is welcome, I managed to figure out at least the things that can be changed through the performance UI.

`08c801103c180020002803300138dc0b40044805500058016000683c70017802800105`

```
08   - unknown, can be 01 as well?
c801 - GPU Clock Frequency
10   - unknown
3c   - Framerate Limit
18   - unknown
00   - Half Rate Shading
2000 - unknown
28   - unknown - on new profiles(?), if Watts are not set, this and the next value are missing
03   - Watts (TDP)
300138dc0b40 - unknown - dc0b does not change when changing settings, while dc0b also refers to 1600 MHz GPU Clock Frequency setting. Unsure if it's related.
04   - Scaling Filter
48   - unknown
05   - FSR Sharpness
500058 - unknown
01   - TDP Limiter enabled
600068 - unknown
3c   - Refresh Rate
70   - unknown
01   - Profile enabled
78   - unknown
02   - Manual GPU Clock Control enabled
800105 - unknown
```

```
08c801103c180020002803300138dc0b40044805500058016000683c70017802800105
  ^^^^  ^^  ^^      ^^            ^^  ^^      ^^      ^^  ^^  ^^
  |     |   |       |             |   |       |       |   |   |
  |     |   |       |             |   |       |       |   |   Manual GPU Clock Control enabled
  |     |   |       |             |   |       |       |   Profile enabled
  |     |   |       |             |   |       |       Refresh Rate
  |     |   |       |             |   |       TDP Limiter enabled
  |     |   |       |             |   FSR Sharpness
  |     |   |       Watts (TDP)   Scaling Filter
  |     |   Half Rate Shading
  |     Framerate Limit
  GPU Clock Frequency
```

## Values:
**After changing any of the values, a full reboot is required for Steam to pick up the changes. Restarting the Steam client from the power menu is not sufficient.**

**GPU Clock Frequency**: `c801` (200), `ac02` (300), `9003` (400), `f403` (500), `d804` (600), `bc05` (700), `a006` (800), `8407` (900), `e807` (1000), `cc08` (1100), `b009` (1200), `940a` (1300), `f80a` (1400), `dc0b` (1500), `c00c` (1600).

**Framerate Limit**: you can enter anything you like, really. `3c` is 60 fps,  `00` is disable limit, defaults would be numbers divisible by the current Refresh Rate. **Verification needed**: what happens if Framerate Limit > Refresh Rate? Should not cause any problems, but better test.

**Half Rate Shading**: `00` for Off, `01` for On.

**Watts** (TDP): Range of `03`-`0f` (3-15W).

**Scaling Filter**: `1` (FSR), `2` (Nearest), `3` (Integer), `4` (Linear).

**FSR Sharpness**: Range of `01`-`05`.

**TDP Limiter enabled**: `00` for Off, `01` for On.

**Refresh Rate**: Range of `28`-`3c` (40-60).

**Profile enabled**: `00` for Off, `01` for On.

**Manual GPU Clock Control enabled**: `01` for Off, `02` for On. (What the...?)

