```python
import subprocess
from gpiozero import Button

shutdown_btn = Button(3)

def shutdown():
	subprocess.call(['shutdown', '-h', 'now'], shell=False)

shutdown_btn.when_released = shutdown
```

Disable I2C to use same button as power on:

`sudo nano /boot/config.txt`

And change:

`dtparam=i2c_arm=off`

`dtparam=i2s=off`