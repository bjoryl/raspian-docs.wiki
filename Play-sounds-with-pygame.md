`sudo apt-get install python3-pygame`

`pip install pygame` (in virtualenv)

`sudo amixer cset numid=3 1` (3,5 mm output)

`sudo amixer cset numid=3 2`(hdmi output)

```python
import pygame.mixer
from time import sleep

pygame.mixer.init(44100, -16, 1, 1024) 

audio1 = pygame.mixer.Sound("static/file.wav")

channel1 = pygame.mixer.Channel(1)

while True:
	channel1.play(audio1)
	sleep(5)
```
