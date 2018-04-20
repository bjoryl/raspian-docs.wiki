**1. Console autologin**

`sudo raspi-config` -> Boot options

**2. Install Chromium, xinit and xdotool**

`sudo apt-get install chromium-browser`

`sudo apt-get install xinit`

`apt-get install xdotool`

**3. Setup kiosk**

`nano ~/.xinitrc`

Add:

```
#!/bin/sh
xset s off
xset s noblank
xset -dpms

exec chromium-browser --incognito --kiosk http://your-site
```

**4. Autostart**

`nano ~/.profile`

Add:

```
if [ -z "$SSH_TTY" ]; then
    startx -- -nocursor
fi
```

Source: http://badlywired.com/2017/09/recipe-for-a-raspberry-pi-kiosk/