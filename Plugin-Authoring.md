# Standard Pattern
```
import asyncio

def _initialise(Handlers, bot=None):
    """
    first, initialise stuff here... 
    then, register handler(s) last
    """
    Handlers.register_handler(_custom_handler)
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

# Available `bot` Functions
A reference to the bot object is frequently provided to commands and handlers.
This section outlines the availability of these functions and general usage instructions.

## Recommended
`bot.user_memory_set(event.user.id_.chat_id, '<keyname>', <keyvalue>)`
* automatically initialises the user memory in `memory.json`
* stores `<keyvalue>` in `<keyname>` 

`bot.user_memory_get(event.user.id_.chat_id, '<keyname>')`
* automatically initialises the user memory in `memory.json`
* returns value stored in `<keyname>` or `None` if unset or null

`bot.conversation_memory_set(event.conv_id, '<keyname>', <keyvalue>)`
* automatically initialises the conversation memory in `memory.json`
* stores `<keyvalue>` in `<keyname>` 

`bot.conversation_memory_get(event.conv_id, '<keyname>')`
* automatically initialises the conversation memory in `memory.json`
* returns value stored in `<keyname>` or `None` if unset or null

`bot.memory.exists(["<keyname>", "<keyname>", ...])`
* checks whether `memory["<keyname>"]["<keyname>"][...]` exists
* returns `None` if the key path cannot be found

`bot.config.exists(["<keyname>", "<keyname>", ...])`
* checks whether `config["<keyname>"]["<keyname>"][...]` exists
* returns `None` if the key path cannot be found

## Low-level
Low-level functions require exception handling.
The type of exceptions raised will be listed as part of the documentation here.

`bot.memory.set_by_path(["<keyname>", "<keyname>", ...], <somevalue>)`
* raises `TypeError` if it cannot create the path
* can only create a new key if all the preceding keys are available
* use `bot.memory.exists(["<keyname>", "<keyname>", ...])` to check
  availability of the key path before executing this command

`bot.memory.get_by_path(["<keyname>", "<keyname>", ...])`
* raises `KeyError` or `TypeError` if keys don't exist

`bot.config.get_by_path(["<keyname>", "<keyname>", ...])`
* raises `KeyError` or `TypeError` if keys don't exist

## Legacy
Functionality in this tier is not recommended for general usage.
They remain in the `bot` object chiefly for backward-compatibility
and consistency.

`bot.get_config_option("<keyname>")`
* gets value stored in `config["<keyname>"]`
* returns `None` if `<keyname>` cannot be found

`bot.get_config_suboption("<conversation id>", "<keyname>")`
* gets value stored in `config["conversations"]["<conversation id>"]["<keyname>"]`
* if `<keyname>` cannot be found, retrieve `config["<keyname>"]` 
  (fallback to `bot.get_config_option("<keyname>")`)
* returns `None` if `<keyname>` cannot be found in either location

`bot.config.set_by_path(["<keyname>", "<keyname>", ...], <somevalue>)`
* raises `TypeError` if it cannot create the path
* can only create a new key if all the preceding keys are available
* avoid dynamically changing `config.json` during bot execution - this file
  should be treated as **READ-ONLY**

# Debugging
* Only basic exception information is output to console.
* To get the full stack trace, you need to [see the bot log](https://github.com/nylonee/hangupsbot#developers-debugging)