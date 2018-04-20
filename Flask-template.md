```python
from flask import Flask, render_template

application = Flask(__name__, instance_relative_config=True)
application.config.from_object('config')
application.config.from_pyfile('config.py')

api_key = application.config['API_KEY']


@application.route("/")
def startpage():
	
	templateData = {
		'title': "Page title"
	}
	
	return render_template('stationsearch.html', **templateData)


@application.errorhandler(404)
def page_not_found(e):
	return render_template('404.html', title="404"), 404

@application.errorhandler(500)
def application_error(e):
	return render_template('500.html', title="500"), 500


if __name__ == '__main__':
	application.run(application)
```

Source: http://flask.pocoo.org/