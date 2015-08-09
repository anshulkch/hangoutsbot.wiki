**DEPRECATION NOTICE: BE ADVISED THAT THIS SINK USES AN OUTDATED PATTERN AND SHOULD NOT BE USED AS A REFERENCE TO DESIGN NEW SINKS. PLEASE USE THE UPDATED [SINK PATTERN](https://github.com/hangoutsbot/hangoutsbot/wiki/Sinks-(2.4-and-above))**

---

Sinks allow the bot to receive external events in the form of JSON-based web
requests. Presently the bot comes pre-packaged with several sinks:
* [GitLab webhook sink]
  (https://github.com/nylonee/hangupsbot/tree/master/hangupsbot/sinks/gitlab) 
    that posts `git push` information in a hangout,
    setup information available below.
* [GitHub webhook sink] 
  (https://github.com/nylonee/hangupsbot/tree/master/hangupsbot/sinks/github) 
    that posts `git push` information in a hangout,
    setup is similar to the GitLab webhook sink
* [Hubot Message Receiver]
  (https://github.com/nylonee/hangupsbot/tree/master/hangupsbot/sinks/hubotreceive)
    more information available on the the dedicated page for
    [hubot integration]
    (https://github.com/nylonee/hangupsbot/wiki/Hubot-Integration)
* [demo sink]
  (https://github.com/nylonee/hangupsbot/tree/master/hangupsbot/sinks/generic)
    that works with `hangupsbot/tests/send.py`

All sinks/receivers are based on `BaseHTTPRequestHandler` - the [demo sink]
  (https://github.com/nylonee/hangupsbot/tree/master/hangupsbot/sinks/generic) 
  is a very basic example.

Some recommendations:
* Always use SSL/TLS, a [self-signed certificate](https://github.com/hangoutsbot/hangoutsbot/wiki/PEM-File-Generation) is better than nothing
* Setting `config.jsonrpc[].name` to "127.0.0.1" will start the sink but only allow connections from `localhost` - use this to debug potentially unsafe sinks.

For documentation on available functions for sink authors, please see: [Functions for Plugin and Bot Developers](Functions-for-Plugin-and-Bot-Developers)

**Important:** When debugging sinks, please note that due to the threading model, exceptions cannot be caught by the bot nor can they be logged directly. You will have to handle your own exceptions and any debug output manually.

The rest of this page documents how to setup integration with GitLab. The instructions are also applicable for the GitHub sink (which uses a fairly similar script).

# GitLab Users: Web Hook Sink/Receiver

**DEPRECATION NOTICE: BE ADVISED THAT THIS SINK USES AN OUTDATED PATTERN AND SHOULD NOT BE USED AS A REFERENCE TO DESIGN NEW SINKS. PLEASE USE THE UPDATED [SINK PATTERN](https://github.com/hangoutsbot/hangoutsbot/wiki/Sinks-(2.4-and-above))**

---

As noted previously, a GitLab-compatible sink is available for posting pushes into
a hangout - these are the configuration instructions:

## configuring and starting the sink

1. Generate a .pem file for SSL/TLS. **This is a mandatory step** as the sink will refuse to start without SSL/TLS. A [self-signed certificate](https://github.com/hangoutsbot/hangoutsbot/wiki/PEM-File-Generation) will do:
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