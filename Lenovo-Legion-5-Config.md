So much to change from default


## Tools not used

AutoKey, auto-cpufreq and gwe for undervolting, CoreCtrl for AMD cpu


## Fonts


I ended up changing the default Fonts by Apple SF Pro and SF Mono for system by Tweak, also in Firefox


## Gnome Extension


[hs65/Gnome-Shell-Extension-Audio-Selector](https://github.com/hs65/Gnome-Shell-Extension-Audio-Selector) `version: 5`

[home-sweet-gnome/dash-to-panel](https://github.com/home-sweet-gnome/dash-to-panel) `version: 50`

<details>
  <summary>Settings</summary>


![Screenshot from 2022-07-23 08-34-02](https://user-images.githubusercontent.com/27303600/180593561-972d78c4-57d3-4b70-bbbf-fe0aaa1cb5d5.png)
![Screenshot from 2022-07-23 08-34-45](https://user-images.githubusercontent.com/27303600/180593562-792c2bc6-fd71-4f94-99b8-cb2cab835dc0.png)
![Screenshot from 2022-07-23 08-34-51](https://user-images.githubusercontent.com/27303600/180593563-73b2c154-a8dd-4ab7-835b-0432e7b2c2ab.png)
![Screenshot from 2022-07-23 08-34-54](https://user-images.githubusercontent.com/27303600/180593565-df209dcf-2b14-4941-93de-9b5bf1a0b82e.png)
![Screenshot from 2022-07-23 08-35-00](https://user-images.githubusercontent.com/27303600/180593566-8e304785-ee64-439c-8d0a-c29c930990c3.png)
![Screenshot from 2022-07-23 08-35-13](https://user-images.githubusercontent.com/27303600/180593568-e1d05283-8ae9-44a3-9ddf-8c623c150ab1.png)

</details>

[Leleat/Tiling-Assistant](https://github.com/Leleat/Tiling-Assistant) `version: 34`



<details>
  <summary>Settings</summary>


![Screenshot from 2022-07-23 08-37-22](https://user-images.githubusercontent.com/27303600/180593628-f0669835-4e0f-4565-b3dd-0bbc360d7d40.png)
![Screenshot from 2022-07-23 08-37-25](https://user-images.githubusercontent.com/27303600/180593631-5ac2c862-8eaf-4a6a-ba33-5aaae67bcd79.png)


</details>


## System settings


Basically disable all the Shortcuts.

See appendix for settings.


## GNOME Tweaks


## Utilities app downloaded


### 3 finger draging

To be honest, not great. Might just disable from now on.

[Tech Stuff and Notes: Enable 3 Finger Drag on Linux](https://blog.carsoncheng.ca/2021/02/enable-3-finger-drag-on-linux.html)

[marsqing/libinput-three-finger-drag: Three-finger-drag support for libinput](https://github.com/marsqing/libinput-three-finger-drag)


*Importance descending*

### [CapitaineJSparrow/emusak-ui](https://github.com/CapitaineJSparrow/emusak-ui)

Life saver, 10 out of 10, no need to tweak your fking tab shortcuts in every apps, just editing in one single file.

Settings I made:
```py
define_keymap(re.compile("^Firefox$", re.IGNORECASE),{
    #...
    K("RC-Y"):          K("C-H"),               # Open the History page same in Safari
})

# ...

define_keymap(lambda wm_class: wm_class.casefold() not in remotes,{
    # ...
    K("RC-Q"):K("Super-q"),                       # SL - Close Apps (popos)
    # ...
}, "General GUI")
```


### [Albert](https://albertlauncher.github.io/)


Use it just since the shortcut for ULauncher isn't working


### [alexmurray/indicator-sensors](https://github.com/alexmurray/indicator-sensors)


Install guide: http://www.webupd8.org/2017/04/polo-is-interesting-new-gtk3-file.html


## Appendix

saved_settings: https://askubuntu.com/questions/1056386/how-do-i-backup-all-gnome-tweaks-configuration.

I don' even wanna bother with syncing...

```
cd ~
dconf dump / > saved_settings.dconf
```

<details>
  <summary>Settings</summary>

```conf
[apps/indicator-sensors/indicator]
display-flags=3
primary-sensor='libsensors/k10temp-pci-00c3/0'

[apps/indicator-sensors/manager]
enabled-sensors=['libsensors/iwlwifi_1-virtual-0/0', 'libsensors/k10temp-pci-00c3/0', 'libsensors/nvme-pci-0200/0', 'nvidia/ThermalSensor0']

[com/github/libpinyin/ibus-libpinyin/libpinyin]
cloud-input-source=0
enable-cloud-input=true
fuzzy-pinyin=true
lookup-table-page-size=5
main-switch=''
network-dictionary-end-timestamp=int64 1600522231
network-dictionary-start-timestamp=int64 1600522231
punct-switch=''
show-suggestion=true
sort-candidate-option=0
trad-switch=''

[io/elementary/appcenter/settings]
cached-drivers=['nvidia-driver-515-server, (kernel modules provided by nvidia-dkms-515-server)', 'nvidia-driver-510-server, (kernel modules provided by nvidia-dkms-510-server)', 'nvidia-driver-470, (kernel modules provided by nvidia-dkms-470)', 'nvidia-driver-515, (kernel modules provided by nvidia-dkms-515)', 'nvidia-driver-510, (kernel modules provided by nvidia-dkms-510)', 'nvidia-driver-470-server, (kernel modules provided by nvidia-dkms-470-server)']
last-refresh-time=int64 1658477754
window-maximized=false
window-position=(61, 516)
window-size=(682, 1600)

[org/gnome/Contacts]
did-initial-setup=true
window-fullscreen=false
window-height=600
window-maximized=false
window-width=800

[org/gnome/Geary]
migrated-config=true
startup-notifications=false

[org/gnome/baobab/ui]
window-size=(960, 600)
window-state=87040

[org/gnome/calculator]
accuracy=9
angle-units='degrees'
base=10
button-mode='basic'
number-format='automatic'
show-thousands=false
show-zeroes=false
source-currency=''
source-units='degree'
target-currency=''
target-units='radian'
window-position=(8, 64)
word-size=64

[org/gnome/calendar]
active-view='week'
window-maximized=false
window-position=(477, 128)
window-size=(800, 854)

[org/gnome/control-center]
last-panel='notifications'

[org/gnome/desktop/app-folders]
folder-children=['Pop-Office', 'Pop-System', 'Pop-Utility']

[org/gnome/desktop/app-folders/folders/Pop-Office]
apps=['libreoffice-calc.desktop', 'libreoffice-draw.desktop', 'libreoffice-impress.desktop', 'libreoffice-math.desktop', 'libreoffice-startcenter.desktop', 'libreoffice-writer.desktop']
name='Office'
translate=true

[org/gnome/desktop/app-folders/folders/Pop-System]
apps=['gnome-language-selector.desktop', 'gnome-session-properties.desktop', 'gnome-system-monitor.desktop', 'im-config.desktop', 'nm-connection-editor.desktop', 'nvidia-settings.desktop', 'org.gnome.baobab.desktop', 'org.gnome.DiskUtility.desktop', 'org.gnome.PowerStats.desktop', 'org.gnome.seahorse.Application.desktop', 'software-properties-gnome.desktop', 'system76-driver.desktop', 'system76-firmware.desktop']
name='System'
translate=true

[org/gnome/desktop/app-folders/folders/Pop-Utility]
apps=['org.gnome.gedit.desktop', 'pop-cosmic-applications.desktop', 'yelp.desktop', 'pop-cosmic-launcher.desktop', 'org.gnome.eog.desktop', 'org.gnome.Evince.desktop', 'com.system76.Popsicle.desktop', 'pop-cosmic-workspaces.desktop', 'org.gnome.font-viewer.desktop', 'simple-scan.desktop', 'info.desktop', 'gucharmap.desktop', 'org.gnome.Totem.desktop', 'org.gnome.Nautilus.desktop', 'org.gnome.Extensions.desktop', 'org.gnome.FileRoller.desktop', 'com.github.donadigo.eddy.desktop', 'org.gnome.Calculator.desktop']
excluded-apps=@as []
name='Utilities'
translate=true

[org/gnome/desktop/background]
color-shading-type='solid'
picture-options='zoom'
picture-uri='file:///home/wyq977/Pictures/Wallpapers/Big-Sur-Mountains.jpg'
picture-uri-dark='file:///home/wyq977/Pictures/Wallpapers/Big-Sur-Mountains.jpg'
primary-color='#000000'
secondary-color='#000000'

[org/gnome/desktop/calendar]
show-weekdate=false

[org/gnome/desktop/input-sources]
current=uint32 0
mru-sources=[('xkb', 'us'), ('ibus', 'libpinyin')]
per-window=false
sources=[('xkb', 'us'), ('ibus', 'libpinyin')]
xkb-options=['ctrl:swapcaps']

[org/gnome/desktop/interface]
clock-format='12h'
clock-show-date=false
clock-show-weekday=false
color-scheme='prefer-dark'
document-font-name='SF Pro Display 11'
enable-hot-corners=false
font-antialiasing='grayscale'
font-hinting='slight'
font-name='SF Pro Display 10'
gtk-enable-primary-paste=false
gtk-theme='Pop-dark'
monospace-font-name='SF Mono 11'
show-battery-percentage=true

[org/gnome/desktop/notifications]
application-children=['io-elementary-appcenter', 'org-gnome-eog', 'gnome-power-panel', 'org-gnome-nautilus', 'gnome-control-center', 'net-lutris-lutris', 'firefox', 'com-valvesoftware-steam', 'org-gnome-gedit', 'indicator-sensors', 'us-zoom-zoom', 'org-gnome-terminal', 'gnome-system-monitor', 'org-gnome-tweaks', 'org-mozilla-thunderbird', 'org-gnome-calculator', 'gnome-printers-panel', 'org-gnome-evolution-alarm-notify', 'org-zotero-zotero', 'ulauncher']

[org/gnome/desktop/notifications/application/com-valvesoftware-steam]
application-id='com.valvesoftware.Steam.desktop'

[org/gnome/desktop/notifications/application/firefox]
application-id='firefox.desktop'

[org/gnome/desktop/notifications/application/gnome-control-center]
application-id='gnome-control-center.desktop'

[org/gnome/desktop/notifications/application/gnome-power-panel]
application-id='gnome-power-panel.desktop'

[org/gnome/desktop/notifications/application/gnome-printers-panel]
application-id='gnome-printers-panel.desktop'

[org/gnome/desktop/notifications/application/gnome-system-monitor]
application-id='gnome-system-monitor.desktop'

[org/gnome/desktop/notifications/application/indicator-sensors]
application-id='indicator-sensors.desktop'

[org/gnome/desktop/notifications/application/io-elementary-appcenter]
application-id='io.elementary.appcenter.desktop'

[org/gnome/desktop/notifications/application/net-lutris-lutris]
application-id='net.lutris.Lutris.desktop'

[org/gnome/desktop/notifications/application/org-gnome-calculator]
application-id='org.gnome.Calculator.desktop'

[org/gnome/desktop/notifications/application/org-gnome-eog]
application-id='org.gnome.eog.desktop'

[org/gnome/desktop/notifications/application/org-gnome-evolution-alarm-notify]
application-id='org.gnome.Evolution-alarm-notify.desktop'

[org/gnome/desktop/notifications/application/org-gnome-gedit]
application-id='org.gnome.gedit.desktop'

[org/gnome/desktop/notifications/application/org-gnome-nautilus]
application-id='org.gnome.Nautilus.desktop'

[org/gnome/desktop/notifications/application/org-gnome-terminal]
application-id='org.gnome.Terminal.desktop'

[org/gnome/desktop/notifications/application/org-gnome-tweaks]
application-id='org.gnome.tweaks.desktop'

[org/gnome/desktop/notifications/application/org-mozilla-thunderbird]
application-id='org.mozilla.Thunderbird.desktop'

[org/gnome/desktop/notifications/application/org-zotero-zotero]
application-id='org.zotero.Zotero.desktop'

[org/gnome/desktop/notifications/application/ulauncher]
application-id='ulauncher.desktop'

[org/gnome/desktop/notifications/application/us-zoom-zoom]
application-id='us.zoom.Zoom.desktop'

[org/gnome/desktop/peripherals/keyboard]
numlock-state=true

[org/gnome/desktop/peripherals/mouse]
accel-profile='default'

[org/gnome/desktop/peripherals/touchpad]
click-method='fingers'
natural-scroll=true
two-finger-scrolling-enabled=true

[org/gnome/desktop/privacy]
remember-recent-files=false
report-technical-problems=false

[org/gnome/desktop/screensaver]
color-shading-type='solid'
lock-delay=uint32 0
lock-enabled=false
picture-options='zoom'
picture-uri='file:///usr/share/backgrounds/pop/ahmadreza-sajadi-10140-edit.jpg'
primary-color='#000000'
secondary-color='#000000'
ubuntu-lock-on-suspend=false

[org/gnome/desktop/search-providers]
disabled=['org.gnome.Contacts.desktop', 'org.gnome.Nautilus.desktop', 'org.gnome.Calculator.desktop', 'org.gnome.Calendar.desktop', 'org.gnome.seahorse.Application.desktop', 'org.gnome.Terminal.desktop']

[org/gnome/desktop/session]
idle-delay=uint32 900

[org/gnome/desktop/wm/keybindings]
activate-window-menu=@as []
begin-move=@as []
begin-resize=@as []
close=['<Super>q', '<Primary><Shift>q']
cycle-group=@as []
cycle-group-backward=@as []
cycle-panels=@as []
cycle-panels-backward=@as []
cycle-windows=@as []
cycle-windows-backward=@as []
move-to-workspace-1=@as []
move-to-workspace-last=@as []
panel-run-dialog=@as []
switch-applications=['<Alt>Tab']
switch-applications-backward=['<Shift><Alt>Tab']
switch-panels=@as []
switch-panels-backward=@as []
switch-to-workspace-1=@as []
switch-to-workspace-down=@as []
switch-to-workspace-last=@as []
switch-to-workspace-up=@as []

[org/gnome/desktop/wm/preferences]
action-middle-click-titlebar='none'
button-layout='appmenu:minimize,maximize,close'
mouse-button-modifier='<Super>'
titlebar-font='SF Pro Display Semi-Bold 10'

[org/gnome/eog/view]
background-color='rgb(0,0,0)'
use-background-color=true

[org/gnome/evince]
document-directory=@ms 'file:///home/wyq977/Downloads'

[org/gnome/evince/default]
window-ratio=(2.143543499149974, 1.930655473568621)

[org/gnome/evolution-data-server]
migrated=true
network-monitor-gio-name=''

[org/gnome/evolution-data-server/calendar]
reminders-past=['e587cf0c1a1ec9722b4484463b1684a407d27f92\n8a7d81e568a28bb046dad314f916823ff7a526c3\t20220716T170000\n1657981800\n1657983600\n1657985400\nBEGIN:VEVENT\r\nDTSTART;TZID=Europe/Zurich:20220716T170000\r\nDTEND;TZID=Europe/Zurich:20220716T173000\r\nDTSTAMP:20220715T151302Z\r\nUID:1599fdb6ab85d1be0e015678bd8bb9db18855ea8\r\nCREATED:20220715T151302Z\r\nX-LIC-ERROR;X-LIC-ERRORTYPE=VALUE-PARSE-ERROR:No value for DESCRIPTION \r\n property. Removing entire property:\r\nLAST-MODIFIED:20220715T151302Z\r\nX-LIC-ERROR;X-LIC-ERRORTYPE=VALUE-PARSE-ERROR:No value for LOCATION \r\n property. Removing entire property:\r\nSEQUENCE:1\r\nSTATUS:CONFIRMED\r\nSUMMARY:Swimming\r\nTRANSP:OPAQUE\r\nX-EVOLUTION-CALDAV-ETAG:63793581182\r\nBEGIN:VALARM\r\nACTION:DISPLAY\r\nDESCRIPTION:This is an event reminder\r\nTRIGGER:-PT30M\r\nX-EVOLUTION-ALARM-UID:8a7d81e568a28bb046dad314f916823ff7a526c3\r\nEND:VALARM\r\nEND:VEVENT\r\n']

[org/gnome/evolution]
default-address-book='e1fea0bf33fc93399a7d73e14332b9f516ed4411'
default-calendar='e587cf0c1a1ec9722b4484463b1684a407d27f92'

[org/gnome/file-roller/dialogs/extract]
recreate-folders=true
skip-newer=false

[org/gnome/file-roller/listing]
list-mode='as-folder'
name-column-width=250
show-path=false
sort-method='name'
sort-type='ascending'

[org/gnome/file-roller/ui]
sidebar-width=200
window-height=480
window-width=600

[org/gnome/gedit/plugins]
active-plugins=['sort', 'spell', 'modelines', 'openlinks', 'filebrowser', 'docinfo']

[org/gnome/gedit/plugins/filebrowser]
root='file:///'
tree-view=true
virtual-root='file:///home/wyq977/.config/kinto'

[org/gnome/gedit/preferences/editor]
background-pattern='none'
display-overview-map=false
scheme='pop-dark'
wrap-last-split-mode='word'

[org/gnome/gedit/preferences/ui]
show-tabs-mode='auto'

[org/gnome/gedit/state/window]
bottom-panel-size=140
side-panel-active-page='GeditWindowDocumentsPanel'
side-panel-size=200
size=(2060, 1242)
state=87168

[org/gnome/gnome-system-monitor]
cpu-stacked-area-chart=true
current-tab='processes'
maximized=false
network-total-in-bits=false
show-dependencies=false
show-whose-processes='user'
window-state=(960, 1050, 720, 0)

[org/gnome/gnome-system-monitor/disktreenew]
col-6-visible=true
col-6-width=0

[org/gnome/gnome-system-monitor/proctree]
col-1-visible=true
col-1-width=56
col-24-visible=false
col-25-visible=false
col-26-visible=false
col-26-width=100
col-8-visible=true
col-8-width=53
columns-order=[0, 15, 2, 3, 4, 6, 8, 12, 1, 9, 10, 11, 13, 14, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26]
sort-col=15
sort-order=0

[org/gnome/libgnomekbd/preview]
height=611
width=1464
x=240
y=135

[org/gnome/mutter]
edge-tiling=false
experimental-features=['x11-randr-fractional-scaling']
overlay-key=''

[org/gnome/mutter/keybindings]
toggle-tiled-left=@as []
toggle-tiled-right=@as []

[org/gnome/nautilus/preferences]
default-folder-viewer='list-view'
search-filter-time-type='last_modified'
search-view='list-view'

[org/gnome/nautilus/window-state]
initial-size=(1600, 978)
maximized=false

[org/gnome/nm-applet/eap/7bd91040-4b7f-47b7-817c-bea15504bbf9]
ignore-ca-cert=true
ignore-phase2-ca-cert=false

[org/gnome/settings-daemon/plugins/color]
night-light-enabled=false
night-light-schedule-automatic=false
night-light-schedule-to=8.0
night-light-temperature=uint32 3289

[org/gnome/settings-daemon/plugins/media-keys]
custom-keybindings=@as []
email=@as []
help=@as []
home=@as []
logout=@as []
magnifier=@as []
magnifier-zoom-in=@as []
magnifier-zoom-out=@as []
screenreader=@as []
screensaver=@as []
terminal=@as []
www=@as []

[org/gnome/settings-daemon/plugins/power]
power-button-action='nothing'
sleep-inactive-battery-timeout=1800
sleep-inactive-battery-type='nothing'

[org/gnome/shell]
app-picker-layout=[{'Pop-Office': <{'position': <0>}>, 'Pop-System': <{'position': <1>}>, 'Pop-Utility': <{'position': <2>}>}, {'us.zoom.Zoom.desktop': <{'position': <0>}>, 'kinto.desktop': <{'position': <1>}>, 'org.gnome.Terminal.desktop': <{'position': <2>}>, 'com.qq.weixin.deepin.desktop': <{'position': <3>}>, 'ulauncher.desktop': <{'position': <4>}>, 'code.desktop': <{'position': <5>}>, 'emusak.desktop': <{'position': <6>}>, 'wine-Programs-Riot Games-League of Legends.desktop': <{'position': <7>}>, 'wine-Programs-Riot Games-Riot Client.desktop': <{'position': <8>}>, 'steam-rom-manager.desktop': <{'position': <9>}>, 'winetricks.desktop': <{'position': <10>}>, 'org.yuzu_emu.yuzu.desktop': <{'position': <11>}>, 'R.desktop': <{'position': <12>}>, 'rstudio.desktop': <{'position': <13>}>, 'vim.desktop': <{'position': <14>}>, 'org.zotero.Zotero.desktop': <{'position': <15>}>, 'org.gnome.tweaks.desktop': <{'position': <16>}>, 'net.agalwood.Motrix.desktop': <{'position': <17>}>, 'indicator-sensors.desktop': <{'position': <18>}>, 'display-im6.q16.desktop': <{'position': <19>}>, 'autokey-gtk.desktop': <{'position': <20>}>, 'com.github.joseexposito.touche.desktop': <{'position': <21>}>}]
disabled-extensions=@as []
enabled-extensions=['ding@rastersoft.com', 'pop-cosmic@system76.com', 'pop-shell@system76.com', 'system76-power@system76.com', 'ubuntu-appindicators@ubuntu.com', 'cosmic-dock@system76.com', 'cosmic-workspaces@system76.com', 'popx11gestures@system76.com', 'sound-output-device-chooser@kgshank.net', 'audio-selector@harald65.simon.gmail.com', 'x11gestures@joseexposito.github.io', 'dash-to-panel@jderose9.github.com', 'apps-menu@gnome-shell-extensions.gcampax.github.com', 'tiling-assistant@leleat-on-github']
favorite-apps=['pop-cosmic-workspaces.desktop', 'pop-cosmic-applications.desktop', 'gnome-control-center.desktop', 'org.gnome.Nautilus.desktop', 'steam.desktop', 'io.elementary.appcenter.desktop', 'firefox.desktop', 'org.gnome.Terminal.desktop']
welcome-dialog-last-shown-version='42.2'

[org/gnome/shell/extensions/audio-selector]
show-input-device-menu=true

[org/gnome/shell/extensions/dash-to-dock]
click-action='minimize-or-previews'
dash-max-icon-size=24
dock-alignment='START'
dock-fixed=true
dock-position='LEFT'
extend-height=true
intellihide=false
manualhide=true
multi-monitor=false

[org/gnome/shell/extensions/dash-to-panel]
animate-app-switch=false
animate-appicon-hover=false
animate-appicon-hover-animation-convexity={'RIPPLE': 2.0, 'PLANK': 1.0}
animate-appicon-hover-animation-duration={'SIMPLE': uint32 160, 'RIPPLE': 130, 'PLANK': 100}
animate-appicon-hover-animation-extent={'RIPPLE': 4, 'PLANK': 4, 'SIMPLE': 1}
animate-appicon-hover-animation-rotation={'SIMPLE': 0, 'RIPPLE': 10, 'PLANK': 0}
animate-appicon-hover-animation-travel={'SIMPLE': 0.29999999999999999, 'RIPPLE': 0.40000000000000002, 'PLANK': 0.0}
animate-appicon-hover-animation-type='SIMPLE'
animate-appicon-hover-animation-zoom={'SIMPLE': 1.0, 'RIPPLE': 1.25, 'PLANK': 2.0}
animate-window-launch=false
appicon-margin=8
appicon-padding=4
available-monitors=[1, 0]
group-apps=true
hotkeys-overlay-combo='TEMPORARILY'
intellihide=false
isolate-monitors=false
isolate-workspaces=false
leave-timeout=150
leftbox-padding=-1
middle-click-action='LAUNCH'
multi-monitors=true
overview-click-to-exit=false
panel-anchors='{"0":"MIDDLE","1":"MIDDLE"}'
panel-element-positions='{"0":[{"element":"showAppsButton","visible":false,"position":"stackedTL"},{"element":"activitiesButton","visible":false,"position":"stackedTL"},{"element":"leftBox","visible":true,"position":"stackedTL"},{"element":"taskbar","visible":true,"position":"stackedTL"},{"element":"centerBox","visible":true,"position":"stackedBR"},{"element":"rightBox","visible":true,"position":"stackedBR"},{"element":"dateMenu","visible":true,"position":"stackedBR"},{"element":"systemMenu","visible":true,"position":"stackedBR"},{"element":"desktopButton","visible":false,"position":"stackedBR"}],"1":[{"element":"showAppsButton","visible":false,"position":"stackedTL"},{"element":"activitiesButton","visible":false,"position":"stackedTL"},{"element":"leftBox","visible":true,"position":"stackedTL"},{"element":"taskbar","visible":true,"position":"stackedTL"},{"element":"centerBox","visible":true,"position":"stackedBR"},{"element":"rightBox","visible":true,"position":"stackedBR"},{"element":"dateMenu","visible":true,"position":"stackedBR"},{"element":"systemMenu","visible":true,"position":"stackedBR"},{"element":"desktopButton","visible":false,"position":"stackedBR"}]}'
panel-lengths='{"0":100,"1":100}'
panel-positions='{"0":"TOP","1":"TOP"}'
panel-sizes='{"0":38,"1":38}'
peek-mode-opacity=50
preview-middle-click-close=false
preview-use-custom-opacity=false
primary-monitor=1
progress-show-count=false
shift-click-action='MINIMIZE'
shift-middle-click-action='LAUNCH'
show-appmenu=false
show-favorites=true
show-favorites-all-monitors=true
show-running-apps=true
show-tooltip=false
show-window-previews=true
show-window-previews-timeout=0
status-icon-padding=-1
stockgs-force-hotcorner=false
stockgs-keep-dash=false
stockgs-keep-top-panel=false
tray-padding=-1
window-preview-animation-time=0
window-preview-fixed-x=false
window-preview-hide-immediate-click=false
window-preview-size=160
window-preview-title-font-weight='inherit'
window-preview-title-position='TOP'

[org/gnome/shell/extensions/pop-cosmic]
clock-alignment='RIGHT'
overlay-key-action='WORKSPACES'
show-applications-button=false
show-workspaces-button=false
workspace-picker-left=true

[org/gnome/shell/extensions/pop-shell]
activate-launcher=@as []
focus-down=@as []
focus-left=@as []
focus-right=@as []
focus-up=@as []
management-orientation=@as []
pop-monitor-down=@as []
pop-monitor-left=@as []
pop-monitor-right=@as []
pop-monitor-up=@as []
pop-workspace-down=@as []
pop-workspace-up=@as []
tile-accept=@as []
tile-by-default=false
tile-enter=@as []
tile-move-down=@as []
tile-move-left=@as []
tile-move-right=@as []
tile-move-up=@as []
tile-orientation=@as []
tile-reject=@as []
tile-resize-down=@as []
tile-resize-left=@as []
tile-resize-right=@as []
tile-resize-up=@as []
tile-swap-down=@as []
tile-swap-left=@as []
tile-swap-right=@as []
tile-swap-up=@as []
toggle-floating=@as []
toggle-stacking=@as []
toggle-stacking-global=@as []

[org/gnome/shell/extensions/sound-output-device-chooser]
hide-menu-icons=true
hide-on-single-device=true
icon-theme='none'
new-profile-identification=false
show-input-slider=true

[org/gnome/shell/extensions/tiling-assistant]
activate-layout0=@as []
activate-layout1=@as []
activate-layout2=@as []
activate-layout3=@as []
auto-tile=@as []
center-window=@as []
changelog-version=34
debugging-free-rects=@as []
debugging-show-tiled-rects=@as []
default-move-mode=0
dynamic-keybinding-behaviour=0
enable-raise-tile-group=true
enable-tiling-popup=false
import-layout-examples=false
restore-window=@as []
search-popup-layout=@as []
tile-bottom-half=['<Control><Alt>Down']
tile-bottomleft-quarter=['<Control>KP_1']
tile-bottomright-quarter=['<Control>KP_3']
tile-edit-mode=@as []
tile-left-half=['<Control><Alt>Left']
tile-maximize=['<Control>KP_5', '<Control>F5']
tile-maximize-horizontally=@as []
tile-maximize-vertically=@as []
tile-right-half=['<Control><Alt>Right']
tile-top-half=['<Control><Alt>Up']
tile-topleft-quarter=['<Control>KP_7']
tile-topright-quarter=['<Control>KP_9']
tiling-popup-all-workspace=true
toggle-always-on-top=@as []
toggle-tiling-popup=@as []

[org/gnome/shell/keybindings]
focus-active-notification=@as []
screenshot-window=['<Shift><Super>dollar', '<Shift><Alt>dollar', '<Primary><Shift>dollar']
show-screen-recording-ui=@as []
show-screenshot-ui=['<Shift><Super>numbersign', '<Shift><Alt>numbersign', '<Primary><Shift>numbersign']
toggle-message-tray=@as []

[org/gnome/shell/overrides]
edge-tiling=false

[org/gnome/shell/weather]
automatic-location=true
locations=@av []

[org/gnome/simple-scan]
document-type='photo'

[org/gnome/system/location]
enabled=false

[org/gnome/terminal/legacy/keybindings]
switch-to-tab-1='<Primary>1'
switch-to-tab-10='<Primary>0'
switch-to-tab-2='<Primary>2'
switch-to-tab-3='<Primary>3'
switch-to-tab-4='<Primary>4'
switch-to-tab-5='<Primary>5'
switch-to-tab-6='<Primary>6'
switch-to-tab-7='<Primary>7'
switch-to-tab-8='<Primary>8'
switch-to-tab-9='<Primary>9'

[org/gtk/gtk4/settings/file-chooser]
date-format='regular'
location-mode='path-bar'
show-hidden=false
show-size-column=true
show-type-column=true
sidebar-width=162
sort-column='name'
sort-directories-first=false
sort-order='ascending'
type-format='category'
window-size=(805, 374)

[org/gtk/settings/color-chooser]
custom-colors=[(0.0, 0.0, 0.45882352941176469, 1.0)]
selected-color=(true, 0.0, 0.0, 0.45882352941176469, 1.0)

[org/gtk/settings/file-chooser]
clock-format='12h'
date-format='regular'
location-mode='path-bar'
show-hidden=true
show-size-column=true
show-type-column=true
sidebar-width=155
sort-column='name'
sort-directories-first=false
sort-order='ascending'
type-format='category'
window-position=(172, 1352)
window-size=(1096, 953)
```

</details>

