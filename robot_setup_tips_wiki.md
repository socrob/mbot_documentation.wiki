Disable screen sleep on ubuntu 16.04
======

More info [here](https://askubuntu.com/questions/788149/stop-monitor-from-going-to-sleep-in-ubuntu-16-04), just execute:

```
gsettings set org.gnome.desktop.session idle-delay 0
```

This will prevent PC2 mbot touchscreen to go to sleep.