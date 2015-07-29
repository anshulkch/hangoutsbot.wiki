Sinks allow the bot to receive external events in the form of JSON-based web requests.

In 2.4 sinks are based on [`BaseBotRequestHandler`]
  (https://github.com/nylonee/hangupsbot/blob/staging/hangupsbot/sinks/base_bot_request_handler.py)
  ([class reference]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-BaseBotRequestHandler-Class)).

This base class provides all the necessary functionality requires to create a simple sink. In fact,
  a new sink can easily be created just by [sub-classing the sink with no changes]
   (https://github.com/nylonee/hangupsbot/blob/staging/hangupsbot/sinks/generic/__init__.py).

# Writing a New Sink

1. Create a new sub-folder in the `hangupsbot/sinks/` folder
2. Create an `__init__.py` file inside the sub-folder with the following base pattern:
```
from sinks import BaseBotRequestHandler

class SimpleMessagePoster(BaseBotRequestHandler):
    # replace the classname with any valid name of your own choosing
    # add class method overrides here
```

For more information about overridable methods, please see the [class documentation]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-BaseBotRequestHandler-Class))
  for the `BaseBotRequestHandler`

# Configuring Sinks

In `config.json`, you can add the new sink to the `jsonrpc` key:
```
"jsonrpc":
    { ...other sinks... },
    {
      "certfile": "/root/server.pem",
      "module": "sinks.generic.SimpleMessagePoster",
      "name": "127.0.0.1",
      "port": 9002
    },
    { ...other sinks... }
```
* The path to a valid `.pem` file for SSL/TLS must be provided in `certfile`. **This is mandatory** 
  as the sink will refuse to start without SSL/TLS. 
  A self-signed certificate will do:
  ```
  openssl req -new -x509 -keyout server.pem -out server.pem -days 365 -nodes
  ```
  For compatibility reasons, if you intend to connect to your bot sink via IP address, ensure the CN 
  (Common Name) of your certificate (when queried) is the same as your actual IP address.

* `module` should match your sink package and class name
* `name` should be the IP address of your server - `127.0.0.1` will suffice if you only intend to connect
  to the sink from the **same server**
* `port` should be unused

# Testing & Debugging Sinks

As of 2.4, all exceptions are logged into the bot log.

There is also a set of [simple sink tests]
  (https://github.com/hangoutsbot/hangoutsbot/tree/staging/hangupsbot/tests)
  that can be adapted to test your own custom sinks:

## [base-send.py](https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/tests/base-send.py)

A simple script that can be executed directly from the Python3 interpreter and used to send messages
  and an optional picture to sinks based on `BaseBotRequestHandler` such as 
  [**sinks.generic.SimpleMessagePoster**]
    (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/sinks/generic/__init__.py).

```
usage: base-send.py [-h] [-i IMAGEPATH] [-n IMAGEFILENAME] url content
positional arguments:
  url                   url to send the data
  content               content to send, quote if it contains spaces
optional arguments:
  -h, --help            show this help message and exit
  -i IMAGEPATH, --imagepath IMAGEPATH
                        image to send as base64-encoded string
  -n IMAGEFILENAME, --imagefilename IMAGEFILENAME
                        image filename
```

Examples:
```
python3 tests/base-send.py https://127.0.0.1:9999/<conv id> "Hello World!"
python3 tests/base-send.py https://127.0.0.1:9999/<conv id> "Hello World!" --imagepath <image file path>

# replace <conv id> and <image file path> appropriately
```

Note: Sink developers may override the default functionality of the `BaseBotRequestHandler`, this may
  prevent this test script from working as intended with those custom sinks.

# Reference Documentation

Please the [class reference for `BaseBotRequestHandler`]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-BaseBotRequestHandler-Class)