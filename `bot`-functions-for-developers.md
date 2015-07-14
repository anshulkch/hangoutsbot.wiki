A reference to the `bot` object is provided to plugins, commands and handlers. The pages linked
  provide documentation for all functionality associated with the object:

* [basic message sending]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-Sending-Messages)
* [conversation and user metadata with permanent conversation memory]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-Permanent-Conversation-Memory)
* [bot memory retrieval and manipulation in `memory.json`]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-Manipulating-memory.json)
* [bot configuration retrieval and manipulation in `config.json`]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-Manipulating-config.json)

And this... (which doesn't fit anywhere else)

**getting the bot's own account**

`bot.user_self()` 

* returns a dictionary containing: `chat_id`, `full_name`, `email` of the bot's account




