Sinks allow the bot to receive external events in the form of JSON-based web
requests. Presently the bot comes pre-packaged with several sinks:
* GitLab-compatible web hook sink that post git pushes in a hangout
* GitHub-compatible web hook sink that post git pushes in a hangout
* demo implementation that works with `hangupsbot/tests/send.py`

The sink/receiver is based on `BaseHTTPRequestHandler` -
`hangoutsbot/sinks/generic/simpledemo.py` is a very basic example.
Some recommendations:
* Always use SSL/TLS, a self-signed certificate is better than nothing
* Setting `config.jsonrpc[].name` to "127.0.0.1" will start the sink but only
  allow connections from localhost - use this to debug potentially unsafe sinks.

For documentation on available functions for sink authors, 
  please see: [available `bot` functions]
    (https://github.com/nylonee/hangupsbot/wiki/%60bot%60-functions-for-developers)

**Important:** When debugging sinks, please note that due to the threading model, exceptions
  cannot be caught by the bot nor can they be logged directly. You will have to handle your 
  own exceptions and any debug output manually.

The rest of this page documents how to setup integration with GitLab and Google Apps Script.

# GitLab Users: Web Hook Sink/Receiver

As noted previously, a GitLab-compatible sink is available for posting pushes into
a hangout - these are the configuration instructions:

## configuring and starting the sink

1. Generate a .pem file for SSL/TLS. It can be generated anywhere
   accessible to the script. **This is a mandatory step** as the sink will refuse
   to start without SSL/TLS. A self-signed certificate will do:
   ```
   openssl req -new -x509 -keyout server.pem -out server.pem -days 365 -nodes
   ```

2. Open the bot's `config.json` file and modify the `jsonrpc` key as follows:
   ```
   ...,
   "jsonrpc": [
     {
       "module": "sinks.gitlab.simplepush.webhookReceiver",
       "certfile": "<location of .pem file>",
       "port": 8000
     }
   ],
   ...
   ```

3. (Re-)start the bot

## configuring gitlab

1. Determine which group hangout you want to receive GitLab events. In that
   hangout, execute `/bot whereami` - the bot will message the id for that
   specific hangout. Record the conversation id.
2. In your GitLab instance, access Project Settings > Web Hooks
3. Select which project events you want to be notified of and specify this URL:
   ```
   https://<your bot ip/domain name>:8000/<conversation id>/
   ```

4. After entering the above, **Add Web Hook**, then test the hook.

# Google Script users: Webhook Sink

A Google Script sink can be configured, for the user to be able to send messages
from Google Scripts directly to the bot. These are the configuration instructions:

## configuring and starting the sink

Important: Still under development, subject to change

1. Generate a .pem file. See the gitlab tutorial above

2. Open the bot's `config.json` file and modify the `jsonrpc` key as follows:
```
...,
"jsonrpc": [
{
  "certfile": "/root/server.pem",
  "module": "sinks.google.scripts.webhookReceiver",
  "name": "INSERT_SERVER_IP",
  "port": 8002
}
],
...
```

3. (Re-)start the bot

## configuring Google Scripts

1. Open up Google Scripts and paste the following:
```
function sendToHangupsBot(conv_id, message) {

  var serveraddress = 'INSERT_YOUR_SERVER_ADDRESS';

  var url = 'https://' + serveraddress + ':8002/' + conv_id + '/';
  var options = {
    'method': 'post',
    'contentType': 'text/html; charset=utf-8',
    'validateHttpsCertificates': false,
    'payload': {'message':message}
  };

  UrlFetchApp.fetch(url, options);
}
```
2. When you need to send a message to a particular hangout, call sendToHangupsBot()
with conv_id as the name of the conversation (use /bot whereami to find that out within hangouts)
and message as the message that you'd like to send.