## macOS setup

*Here I document details or miscellaneous things not in src*

### Disable message on terminal

Ref: https://gist.github.com/olety/cd3996605429c35b338e992d2df7708a

```bash
cd ~
touch .hushlogin
# To rollback the changes, just rm .hushlogin
```

### Disable the red dot in system preferences


```bash
defaults delete com.apple.systempreferences AttentionPrefBundleIDs; killall Dock
```

https://apple.stackexchange.com/a/386497

https://apple.stackexchange.com/a/344279/53510

### Hiding the  `TV` folder in Movies

```bash
chflags hidden ~/Movies/TV
```


https://superuser.com/questions/1759412/why-can-t-i-delete-the-tv-application-from-macos-ventura

## [[Lenovo Legion 5 | Lenovo-Legion-5]]

* [[Troubleshooting | Lenovo-Legion-5-troubleshooting]]

* [[Games | Lenovo-Legion-5-Games]]

* [[Config | Lenovo-Legion-5-Config]]

* [[WeChat on Linux | WeChat-on-Linux]]