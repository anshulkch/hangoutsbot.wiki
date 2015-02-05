# Nomenclature
* **plugins** extend bot commands (i.e. `/bot <command>`) and allows custom triggers (e.g. `/me <command>`)
  * now also supports functionality previously reserved for *hooks*, adding specialised handlers 
    for message receiving, chat renaming, membership changes and message sending 
* **sinks** (a.k.a. *receivers/listeners*), are threaded web-servers that process requests from external sources such as GitHub, Gitlab, etc.
* (deprecated) **hooks** provide low-level access to bot events such as when a chat is received, renamed, etc.
  * functionality overlaps with *plugins*

# Quick-References/Examples
* **plugins** - creating new bot commands and triggers for hangouts users
  * `/bot diceroll`, `/bot coinflip`, `/me rolls dice` and `/me flips a coin` - 
    https://github.com/nylonee/hangupsbot/blob/plugins/hangupsbot/plugins/chance.py
  * `/bot easteregg <parameters ...>` - 
    https://github.com/nylonee/hangupsbot/blob/plugins/hangupsbot/plugins/easteregg.py - 
* **hooks** - reacting to internal events
  * log all chat events into file -
    https://github.com/nylonee/hangupsbot/blob/master/hangupsbot/hooks/chatlogger/writer.py
  * advanced: interbot-messaging (sends chats to Hubot) -
    https://github.com/nylonee/hangupsbot/blob/master/hangupsbot/hooks/hubotsend/post.py
* **sinks** - receiving external events
  * receive and post push events into a hangout from github webhook -
    https://github.com/nylonee/hangupsbot/blob/master/hangupsbot/sinks/github/simplepush.py
  * advanced: interbot-messaging (receive replies from Hubot) -
    https://github.com/nylonee/hangupsbot/blob/master/hangupsbot/sinks/hubotreceive/post.py         

# Plugin Authoring
## Standard Pattern
```
import asyncio

def _initialise(command):
    """
    first, initialise stuff here... 
    then, register handler(s) last
    """
    command.register_handler(_custom_handler)
    return ["custom_command"]


@asyncio.coroutine
def _custom_handler(bot, event, command):
    if "somethinghappened" in event.text
        yield from command.run(bot, event, *["custom_command"])


def custom_command(bot, event, *args):
    print("something happened!")
```

* `_initialise`/`_initialize` is called automatically when the plugin is loaded
  * optionally, it can return a list of `<command>`s that will be available as 
    `/bot <command>` (manual introspection)
  * returning `None` (or not `return`-ing at all) will make all defined functions 
    available as a `/bot` command (via automatic introspection) EXCEPT:
    * the reserved function names: `_initialise` and `_initialize`; 
    * plugin file names beginning with an underscore or dot; and,
    * plugin file names not ending with extension `.py`
* `register_handler(function, type="message")` registers custom handlers for 
  specific bot events:
  * `message` - fires on message received
    * default handler if `type` not specified
    * handler prototype: `def on_receive(bot, event, command)`
    * decorate with `@asyncio.coroutine`
  * `rename` - fires on chat rename event
    * handler prototype: `def on_rename(bot, event, command)`
    * decorate with `@asyncio.coroutine
  * `membership` - fires when users join or leave the chat
    * handler prototype: `def on_membership(bot, event, command)`
    * decorate with `@asyncio.coroutine`
  * `sending` - **low-level** modification of bot messages
    * handler prototype: `def on_send(bot, broadcast_list, context)`
    * standard function i.e. **not** decorated with `@asyncio.coroutine`
    * `broadcast_list` is a tuple consisting of `(conversation_id, chat_segments)`
* `register_handler` last just before `return`-ing so that any exceptions in preceding code 
  will ensure a handler won't be erroneously registered 
* `_custom_handler` (or whatever function name you desire) is only required when 
  implementing something that does not use the syntax `/bot <command>` e.g. 
  responding to a specific keyword, or custom trigger `/xyz`, etc.
* In the above pattern, `custom_command` will be available as a `/bot` command: 
  `/bot custom_command`. It will also be executed every time somebody says 
  "somethinghappened" in the chat.

## Plugin Debugging
* Only basic exception information is output to console.
* To get the full stack trace, you need to [see the bot log](https://github.com/nylonee/hangupsbot#developers-debugging)