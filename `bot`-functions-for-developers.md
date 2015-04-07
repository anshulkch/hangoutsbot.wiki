A reference to the `bot` object is frequently provided to commands and handlers.
This section outlines the availability of these functions and general usage instructions.

## Recommended

### Miscellaneous

`bot.get_users_in_conversation(<conversation id | [list of conversation ids]>)` 
* returns a list containing all [User]
    (https://github.com/tdryer/hangups/blob/master/hangups/user.py#L12)s 
  for the given conversation id(s)

`bot.user_self()` 
* returns a dictionary containing: `chat_id`, `full_name`, `email` of the bot's account

`bot.get_name(<User object>)`
* returns a full_name of a user from memory. If it can't find the full_name, it will return 'unknown'.

### Sending messages

`bot.send_html_to_conversation(<conversation id>, <html>)`
* sends a html-formatted message to matching conversation
* does not return anything

`bot.send_html_to_user(<user id>, <html>)`
* sends a html-formatted message to a 1-on-1 conversation with matching user
* user must have previously opened a 1-on-1 with the bot
* returns `False` if no 1-on-1 conversation found
  * `True` if found

`bot.send_html_to_user_or_conversation(<user or conversation id>, <html>)`
* sends a html-formatted message to matching user/conversation id
* checks whether id matches any user before trying to send to a conversation

### Setting/retrieving memory

`bot.user_memory_set(event.user.id_.chat_id, <keyname>, <keyvalue>)`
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

#### Memory Examples

* An [annotated structure](https://gist.github.com/endofline/dd7f67adb4943d59c25d)
  of `memory.json` with some comments on how the above functions interact with it.
* There is also an [example of manually iterating/searching conversation memory]
  (https://gist.github.com/endofline/6b73591b69557ddc514d)
* An [example plugin]
  (https://github.com/nylonee/hangupsbot/blob/staging/hangupsbot/plugins/example_memory.py)
  demonstrating setting, retrieving and removing user and conversation memory

### Retrieving configuration

`bot.config.exists(["<keyname>", "<keyname>", ...])`
* checks whether `config["<keyname>"]["<keyname>"][...]` exists
* returns `None` if the key path cannot be found

## Low-level
Low-level functions require exception handling.
The type of exceptions raised will be listed as part of the documentation here.

### Setting/retrieving/deleting memory

`bot.memory.set_by_path(["<keyname>", "<keyname>", ...], <somevalue>)`
* raises `TypeError` if it cannot create the path
* can only create a new key if all the preceding keys are available
* use `bot.memory.exists(["<keyname>", "<keyname>", ...])` to check
  availability of the key path before executing this command

`bot.memory.get_by_path(["<keyname>", "<keyname>", ...])`
* raises `KeyError` or `TypeError` if keys don't exist

`bot.memory.pop_by_path(["<keyname>", "<keyname>", ...])`
* deletes/removes the last key specified from the preceding path
* raises `KeyError` or `TypeError` if keys don't exist

### Retrieving configuration

`bot.config.get_by_path(["<keyname>", "<keyname>", ...])`
* raises `KeyError` or `TypeError` if keys don't exist

## Legacy
Functionality in this tier is not recommended for general usage.
They remain in the `bot` object chiefly for backward-compatibility
and consistency.

### Sending messages
```
external_send_message(conversation_id, text)
external_send_message_parsed(conversation_id, html)
```
* legacy functionality to send messages to a conversation
* used by some sinks/hooks 

### Retrieving configuration

`bot.get_config_option("<keyname>")`
* gets value stored in `config["<keyname>"]`
* returns `None` if `<keyname>` cannot be found

`bot.get_config_suboption("<conversation id>", "<keyname>")`
* gets value stored in `config["conversations"]["<conversation id>"]["<keyname>"]`
* if `<keyname>` cannot be found, retrieve `config["<keyname>"]` 
  (fallback to `bot.get_config_option("<keyname>")`)
* returns `None` if `<keyname>` cannot be found in either location

### Setting configuration (not recommended)

`bot.config.set_by_path(["<keyname>", "<keyname>", ...], <somevalue>)`
* raises `TypeError` if it cannot create the path
* can only create a new key if all the preceding keys are available
* avoid dynamically changing `config.json` during bot execution - this file
  should be treated as **READ-ONLY**