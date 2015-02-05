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
  * reading and writing user and conversation memory - 
    https://github.com/nylonee/hangupsbot/blob/staging/hangupsbot/plugins/example_memory.py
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
Section moved to https://github.com/nylonee/hangupsbot/wiki/Plugin-Authoring
## Standard Pattern
Section moved to https://github.com/nylonee/hangupsbot/wiki/Plugin-Authoring#standard-pattern
## Plugin Debugging
Section moved to https://github.com/nylonee/hangupsbot/wiki/Plugin-Authoring#debugging