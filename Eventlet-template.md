```
python
from gpiozero import LED, Button
from time import sleep
import random
import requests
import eventlet

button1 = Button(26)

post_url = "URL"

eventq = eventlet.queue.Queue()
pool = eventlet.GreenPool()


def api_post( value ):
	payload = {'field1': value}

	try:
		r = requests.post(post_url, data = payload, timeout=1)
		r.raise_for_status()
		# Sucess
	except requests.exceptions.HTTPError as errh:
		print ("Http Error:",errh)
	except requests.exceptions.ConnectionError as errc:
		print ("Error Connecting:",errc)
	except requests.exceptions.Timeout as errt:
		print ("Timeout Error:",errt)
	except requests.exceptions.RequestException as err:
		print ("OOps: Something Else",err)
	
	return


def button_pressed(button, number):
	while button.is_pressed:
		sleep(0.1)
	eventq.put(number)
	
	return


def background():		
	while True:
		if(eventq.empty() == False):
			value = eventq.get()
			api_post(value)
		eventlet.sleep(1)
		

def main():
	while True: 
		if button1.is_pressed:
			button_pressed(button1, 1)
		
		eventlet.sleep(0.1)


if __name__ == "__main__":
	eventlet.monkey_patch() 
	pool.spawn(background)
	pool.spawn(main)
	pool.waitall()
	
	

```