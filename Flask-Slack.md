```python
from flask import Flask
import requests

application = Flask(__name__, instance_relative_config=True)
application.config.from_object('config')
application.config.from_pyfile('config.py')


@application.route("/slack/message_actions/", methods=['POST'])
def slackresponse():
  if request.method == 'POST':
      data = json.loads(request.form["payload"]) # a multidict containing POST data
      slackjson = {}
      response = requests.post(
        data['response_url'], json=slackjson,
        headers={'Content-Type': 'application/json'}
      )
      
      return (""), 200

@application.route("/slack/slashcommand/", methods=['POST'])
def slackslash():
    if request.method == 'POST':
        data = request.form # a multidict containing POST data
        body = data['text']
        
        slackjson = {}

        response = requests.post(
          data['response_url'], json=slackjson,
          headers={'Content-Type': 'application/json'}
        )
        return (""), 200


if __name__ == '__main__':
	application.run(application)

```