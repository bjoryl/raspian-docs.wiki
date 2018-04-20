**1. Change default password** 

`sudo raspi-config`

**2. Setup new account** 

`sudo /usr/sbin/useradd --groups sudo -m [userName]`

**3. Add new account to same group as pi**

`sudo usermod [userName] -a -G pi,adm,dialout,cdrom,sudo,audio,video,plugdev,games,users,input,netdev,spi,i2c,gpio`

**4. Sudo without password**

`sudo visudo`

Scroll down to the bottom of the file and duplicate the entry for "pi", using the new users name. 

**5. Set password**

`sudo passwd [userName]`

**6. Delete pi account**

`sudo userdel -r pi`

**7. Generate ssh key (MacOS)**

`ssh-keygen -t ed25519 -o -a 100`

`cd ~/.ssh`

Open public key file (.pub) and copy the contents to move to your remote machine.

**8. Add authorized key to Pi**

`sudo nano ~/.ssh/authorized_keys`

Paste public key

**9. Hardening ssh (only key authentication etc.)**

`sudo nano /etc/ssh/ssh_config`

Replace content with: https://github.com/bjoryl/raspian-docs/wiki/ssh_config

**10. Disable root account**

sudo nano /etc/ssh/sshd_config

Replace content with: https://github.com/bjoryl/raspian-docs/wiki/sshd_config

***

Sources:

https://makezine.com/2017/09/07/secure-your-raspberry-pi-against-attackers/

https://www.raspberrypi.org/forums/viewtopic.php?t=169079

http://www.instructables.com/id/Raspberry-Pi-SSH-Hardening/