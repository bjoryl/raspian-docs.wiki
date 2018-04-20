`sudo nano /etc/systemd/systemd.conf`

Change: `#RuntimeWatchdogSec=` to: `RuntimeWatchdogSec=10s`

Change `#ShutdownWatchdogSec=` to: `ShutdownWatchdogSec=10min`

`sudo reboot`