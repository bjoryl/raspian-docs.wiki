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

```html
<!DOCTYPE html>
	<head>
		{% block head %}
		<title>{% block title %}{% endblock %}</title>
		
		<script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/socket.io/1.3.6/socket.io.min.js"></script>
		<script
		  src="http://code.jquery.com/jquery-3.3.1.min.js"
		  integrity="sha256-FgpCb/KJQlLNfOu91ta32o/NMZxltwRo8QtmkMRdAu8="
		  crossorigin="anonymous"></script>
				
		<script type="text/javascript" charset="utf-8">
			
			
			
			$(document).ready(function(){
				// start up the SocketIO connection to the server - the namespace 'rpi' is also included here if necessary
				var socket = io.connect('http://' + document.domain + ':' + location.port + '/rpi');
				
				$('body').delay(100).fadeIn(100);

				// this is a callback that triggers when the "my response" event is emitted by the server.
				socket.on('redirect', function(msg) {
	        event.preventDefault();
	        var newLocation = msg.data;
	        $('body').fadeOut(100, function () {
	            window.location = newLocation;
	        });
				});
			});
		
		</script>
		
		<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
			
		<link rel="stylesheet" href="{{ url_for('static', filename='styles.css') }}"/>
		<meta charset="utf-8">
		<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
		{% endblock %}
	</head>

	<body class="{{ line }}">
		<main role="main" class="container">
		{% block content %}{% endblock %}
		</main>
	</body>
</html>
```

Source: 

https://flask-socketio.readthedocs.io/en/latest/

https://www.shanelynn.ie/asynchronous-updates-to-a-webpage-with-flask-and-socket-io/