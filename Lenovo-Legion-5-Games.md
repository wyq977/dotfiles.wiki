For some reasons, the emulator for Nintendo Switch (Yuzu, flatpak) do not use the NVIDIA GPU despite I opened it. Weird. Switching to Discrete Graphics only mode in Pop!_OS


## Lutris


*Mainly just LoL*

### Settings

Just followed the official guide with the following tweaks:

<details>
  <summary>Runner options</summary>
  
![Screenshot from 2022-07-23 07-59-17](https://user-images.githubusercontent.com/27303600/180592646-06e73d12-fa49-44e0-9f61-088f6e50366b.png)

</details>

<details>
  <summary>System options</summary>

![Screenshot from 2022-07-23 07-59-38](https://user-images.githubusercontent.com/27303600/180592648-0cf9a530-7d7e-448f-a1c3-e6612a398416.png)

</details>

Weirdly, the first couple of time I start up using default, the mouse moving is so slow so I used the Windowed(virtual desktop). It works for some time but mouse and keyboard stop working in LoL client in Windowed mode after Alt-Tab back and forth from other apps. I later disabled Windowed mode and it works just fine WTF !? 

Ref: [❓ 'Sticky' mouse when interacting with the ping menu or moving your champion in game, cannot move camera or wrong mouse clicks, etc.](https://old.reddit.com/r/leagueoflinux/wiki/index#wiki_3a_-_common_problems_and_how_to_solve_them)


### Making the icon on Applications a lot better


*Why me doing this???*

Editing the `.desktop` and add `Icon=/path/to/png` in `~/.local/share/applications/wine/Programs/Riot Games`.

Log out or Restart to take effects.

Icons downloaded from https://macosicons.com/ and converted into `png`.


### Adding LoL to Steam library as a non-Steam game

Following [How to add Lutris games to Steam - Imgur](https://imgur.com/a/2L8uy)

* TARGET:

```
"/usr/games/lutris"
```

* START IN:

```
"/usr/games/"
```

* LAUNCH OPTIONS

```
lutris:rungame/league-of-legends
```


## Yuzu


Keys and system files are obtained from [CapitaineJSparrow/emusak-ui](https://github.com/CapitaineJSparrow/emusak-ui)


All games are obtained legally from my Switch machine


## Steam


*Note*: Pop!_Shop provide both the `deb` or the `flatpak` versions but I switched to `deb` there's a lot less access/storage issue, e.g. `flatpak` Steam cannot open Lutris or non-Steam games added.


### CS:GO

Adding `-vulkan` will cause random fps dips which can be solved by disabling the steam in-game overlay.

### Settings:


* Family: 
    * Family Library Sharing :heavy_check_mark:
* In-Game:
    * Steam overlay :x:
    * Top-left FPS counter :heavy_check_mark:
* Library: Add a Folder and makes it default
* Music: Remove steam folder
* Broadcasting: :x:
* Remote Play: :x:
* Web Browser: Change home page to `about:blank`
* Steam Play: Steam Play for all other titles :heavy_check_mark:


### Custom artwork


Pictures downloaded from [Home - SteamGridDB](https://www.steamgriddb.com/)

To add cover in normal mode or Big Screen mode is simple by right clicking and add custom artwork

It's difficult to manage hero/icon, etc.

You need to find the data containing the `grid` pictures as well as the game id.

On my machine, it's located on `~/.steam/steam/userdata/NUMBER/config/grid`, upon opening that directory, you can easily copy and paste the pictures and modify names.


### Adding Yuzu (flatpak) ROMs to Steam by Steam ROM Manager


Settings (Global)
* Steam Directory: `~/.steam/steam`
* ROMs Directory: `~/Games`

Yuzu(Flatpak), after importing the preset
* Steam Directory: `${steamdirglobal}`
* ROMs Directory: `${romsdirglobal}/switch/games`
* Users: `${steamusername}`
* Command line arguments: `run org.yuzu_emu.yuzu -f -g "${filePath}"`
