`pip install rpi_backlight`

`sudo nano /etc/udev/rules.d/backlight-permissions.rules`

Insert:

`SUBSYSTEM=="backlight",RUN+="/bin/chmod 666 /sys/class/backlight/%k/brightness /sys/class/backlight/%k/bl_power"`

```python
import rpi_backlight as bl

pir = MotionSensor(4)

def listen():
	displayison = False
	maxidle = 2*60 # seconds
	lastsignaled = 0
	bl.set_brightness(255)
	while True:
		now = time.time()
		if (pir.motion_detected):
			
			if (not displayison):
				bl.set_brightness(255)
				displayison = True
				lastsignaled = now

		else:
				if (now-lastsignaled > maxidle):			
					if (displayison):
						bl.set_brightness(11)
						displayison = False
						
		
		eventlet.sleep(1)
	
```

Source:
https://github.com/linusg/rpi-backlight