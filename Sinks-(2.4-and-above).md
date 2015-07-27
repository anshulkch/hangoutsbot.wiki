Sinks allow the bot to receive external events in the form of JSON-based web requests.

In 2.4 sinks are based on the framework-provided [`BaseBotRequestHandler`]
  (https://github.com/nylonee/hangupsbot/blob/staging/hangupsbot/sinks/base_bot_request_handler.py).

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

For more information about overridable methods, please see documentation on [`BaseBotRequestHandler`]
  (https://github.com/nylonee/hangupsbot/wiki/Sinks-(2.4-and-above)#basebotrequesthandler).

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
  that can be adapted to test your own custom sinks.

## base-send.py

Source: https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/tests/base-send.py

Works with sinks based derived from `BaseBotRequestHandler` e.g. **sinks.generic.SimpleMessagePoster**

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

# Reference Documentation

## `BaseBotRequestHandler`

`BaseBotRequestHandler.do_POST()`

* processes incoming POST request
* pseudo-code:
  * breaks request into:
    * `path` - the URL component following the domain name
    * `query_string` - the URL component following the path
    * `content` - string payload in the body of the request (expected to be JSON)
  * calls `BaseBotRequestHandler.send_data`

`BaseBotRequestHandler.process_request(path, query_string, content)`

* if overridden, decorate with `@asyncio.coroutine`
* pseudo-code:
  * receives `path`, `query_string` and `content`
    * `path` is split by "/" and the first element of the resulting list is assumed to be a target
      `conversation_id` (to send a message)
    * `query_string` is ignored
    * `content` is assumed to be valid JSON and parsed into `dict payload`:
      * `payload["echo"]` will be the html-formatted message to send
      * `payload["image"]` can consist of two subkeys:
        * `payload["image"]["base64encoded"]` is a base64-encoded string of an image to send, it is decoded
          into a `io.BytesIO` object `image_data`
        * `payload["image"]["filename"]` is the filename of the image and assigned to `image_filename`
  * calls `send_data(conversation_id, html, image_data=None, image_filename=None)`

`BaseBotRequestHandler.send_data(conversation_id, html, image_data=None, image_filename=None)`

* sends a message containing html-formatted text and/or an image to a conversation
* if overridden, decorate with `@asyncio.coroutine`
* pseudo-code:
  * if `image_data` is provided, the image will be automatically uploaded for use by the bot
    * `image_filename` is optional but recommended - since the extension determines the type of image
      uploaded
  * `html` is parsed by the available parser in the bot - as of 2.4 the parser supports 
    simplified Markdown and HTML
  * sends the message to the appropriate conversation