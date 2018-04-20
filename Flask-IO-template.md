```python
from flask import Flask, render_template, request, redirect, url_for, current_app
from flask_caching import Cache
import datetime
import time
import subprocess
import requests
from flask_socketio import SocketIO
import eventlet

from gpiozero import Button

cache = Cache()

application = Flask(__name__, instance_relative_config=True)
application.config.from_object('config')
application.config.from_pyfile('config.py')

socketio = SocketIO(application)

cache.init_app(application)

api_key = application.config['API_KEY']

button1 = Button(21)

eventq = eventlet.queue.Queue()



def shutdown():
	subprocess.call(['shutdown', '-h', 'now'], shell=False)


def bg_emit(value):
	socketio.emit('redirect', {'data': value}, namespace='/rpi')

def eventq_add(value):
	eventq.put(value)
	time.sleep(0.1)

	
def button1_release():
	value = "value"
	eventq_add(value)
 
button1.when_released = button1_release
shutdown_btn.when_released = shutdown


def listen():
	while True:				
		if(eventq.empty() == False):
			bg_emit(eventq.get())
		eventlet.sleep(0.1)
		

eventlet.spawn(listen)


@cache.memoize(60)
def apicall(search):
	url = "API URL"
	key = api_key
	payload = {'key': key, 'string': search}
	r = requests.get(url, params=payload)
	return r.json()


@application.route("/")
def startsearch():
	
	templateData = {
		'title': "Page title"
	}
	
	return render_template('template.html', **templateData)


@application.errorhandler(404)
def page_not_found(e):
	return render_template('404.html', title="404"), 404

@application.errorhandler(500)
def application_error(e):
	return render_template('500.html', title="500"), 500


if __name__ == '__main__':
	from gevent import monkey
	monkey.patch_all()
	socketio.run(application)
```

Source: 

https://flask-socketio.readthedocs.io/en/latest/

https://www.shanelynn.ie/asynchronous-updates-to-a-webpage-with-flask-and-socket-io/