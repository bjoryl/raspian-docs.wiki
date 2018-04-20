MacOS terminal commands:

Open up the boot partition
`cd /Volumes/boot` 

Add to the bottom of the config.txt file `dtoverlay=dwc2` on a new line

Open up the cmdline.txt. Insert `modules-load=dwc2,g_ether` after `rootwait`

`ssh user@raspberrypi.local`

***

Source: https://blog.gbaman.info/?p=791