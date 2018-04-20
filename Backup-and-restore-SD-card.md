MacOS terminal commands:

## CREATE SD ##
`df -h`

`sudo diskutil unmount /dev/disk2s1`

`sudo dd bs=1m if=~/raspbian-image.img of=/dev/rdisk2`

`sudo diskutil eject /dev/rdisk2`


## MAKE BACKUP ##
`df -h`

`sudo diskutil unmount /dev/disk2s1`

`sudo dd if=/dev/disk2 of=~/sd-card-image.img bs=1m count=3000`

`sudo diskutil eject /dev/rdisk2`

***

Change disk2s1 and rdisk2 based on the `df -h` result

To limit the size of the image use `count=3000`(=3GB)

***

Source: http://blog.smalleycreative.com/linux/setup-a-headless-raspberry-pi-with-raspbian-jessie-on-os-x/