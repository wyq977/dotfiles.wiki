## Config

Captured by [neofetch](https://github.com/dylanaraps/neofetch)

![Screenshot from 2022-07-15 09-31-46](https://user-images.githubusercontent.com/27303600/179174872-63c66275-33e5-4d03-b210-d53bc9794d86.png)


## Installing Pop!_OS

It's surprisingly easy compared with macOS and Windows as the default installation already disable most of the annoying ads, privacy tracking features. The images with NVIDIA drive is ~ 4 GB.

I just clicked the simple install without manual config about drives, swap as I do not need dual boot at the moment.


## Settings I changed

After installing the GNOME Tweaks, I immediately switched the Caps Lock and Ctrl like any sane person would!

[Disable recent files : pop_os](https://www.reddit.com/r/pop_os/comments/mzc0n1/disable_recent_files/)

[How do I remove both the Fullscreen warning notification and the transition animation in switching to/back from fullscreen? (Firefox latest 2021)](https://support.mozilla.org/en-US/questions/1320136)

[User script and bookmarklet for copying current page title and URL as a Markdown link](https://gist.github.com/ghing/21fd86632546363b4d668b47d3bf3166)

!!! A quick look alternative !!! [GNOME Sushi](https://gitlab.gnome.org/GNOME/sushi)


### Keyboard remap

[sezanzeb/input-remapper: 🎮 An easy to use tool to change the mapping of your input device buttons.](https://github.com/sezanzeb/input-remapper)
    Not really good, have to set per keyboard basis and sometimes after rebooting it needs to be restarted
Switch Ctrl and Caps Lock in Tweaks


## Flatpak


Pop store provides both the flatpak as well as the deb. I am a bit hesitated as to which ones I should use.

Flatpak: sandbox, contained, not gonna mess with the dependencies upon install/uninstall
Deb: config and stuff will be in the *default* location like `.local`, `.config`, and `.steam`

For example, I cannot call `code` in terminal since the binary from the vscode (flatpak) is not added to `PATH`.

[launch vs code from the terminal : pop_os](https://www.reddit.com/r/pop_os/comments/kvoaq5/launch_vs_code_from_the_terminal/)

The steam rom manager (flatpak) can not find steam config in `~/.var/app/com.valvesoftware.Steam`


## Deb


Purge a pkg and its dependencies without destroying everything...

[purge - Using apt-get to remove packages and dependencies - Ask Ubuntu](https://askubuntu.com/questions/708701/using-apt-get-to-remove-packages-and-dependencies)



## Work software and lib


### R


[Ubuntu Packages For R - Full Instructions](https://cran.r-project.org/bin/linux/ubuntu/fullREADME.html), installed OpenBLAS afterwards

Rstudio: download from https://www.rstudio.com/products/rstudio/download/ and `dpkg` install

#### Bugs/Misc things on Linux machine

With `renv` and VSCode, both the `languageserver` and `httpgd` needs to be
installed on a per-project basic (on each `renv` library) to avoid VSCode popup.

Viewing data on VSCode is not great as it only supports 
[a few](https://github.com/REditorSupport/vscode-R/wiki/Interactive-viewers#data-viewer)

`renv` snapshot type is important for a proper back up.

* https://bookdown.org/yihui/rmarkdown/html-document.html

#### preprocessCore BLAS lib problem

With the default `OpenBLAS` installed for Matrix library, it seems that whenever
some functions in the package `preprocessCore` is called, a error like this will
occur:

```
ERROR; return code from pthread_create() is 22


Error in rma(my.affy, normalize = F, background = F) : 
  ERROR; return code from pthread_create() is 22
```

I have read some info. on Google as well as the github's Repo issues. The 
solutions seems to be install the github version manually, with the option
of `--disable-threading`.

However, that did not work in my case, might have been the `renv` I used.

I came across a Docker image solved this by switching to Atlas BLAS lib.

https://hub.docker.com/r/vladpopovici/rserver

#### Switching Lib on Pop!_OS/Ubuntu

Details: https://csantill.github.io/RPerformanceWBLAS/

After installing BLAS lib

```shell
# install OpenBLAS ATLAS
sudo apt-get install libopenblas-base libatlas3-base
# change libblas
sudo update-alternatives --config libblas.so.3-x86_64-linux-gnu
```


#### TODO

1. Speed comparison: I don't think it will be big diff.
2. Check if multi-threading is possible

### Miniforge


Just bash the damn script from [Miniforge3-Linux-x86_64](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh)


## Games


[LoL](https://www.reddit.com/r/leagueoflinux/)


## TODO


* Change the common key shortcut like copy and paste, `Super + C`
* Enable 3 finger dragging like macOS, maybe [pop-os/touchegg: Pop!_OS fork of https://github.com/JoseExposito/touchegg](https://github.com/pop-os/touchegg#using-touch%C3%A9)
* Change default trackpad swipe gestures, still no idea what are available.
* Install something like Raycast or Alfred and disable super key
* Keyboard modifier like Ahk or Karabiner
* Check out some steam skins and disable the ungodly what's new in Library...
    * [Any way to get rid of "what's new" in library? : Steam](https://www.reddit.com/r/Steam/comments/gv8m39/any_way_to_get_rid_of_whats_new_in_library/)
* [Switch-Emulators-Guide/Yuzu.md at main · Abd-007/Switch-Emulators-Guide](https://github.com/Abd-007/Switch-Emulators-Guide/blob/main/Yuzu.md)
* What BLAS lib should I use for faster py and R
    * [apt - Why are there so many OpenBLAS packages and which one would yield fastest results? - Ask Ubuntu](https://askubuntu.com/questions/1318554/why-are-there-so-many-openblas-packages-and-which-one-would-yield-fastest-result)

