The bot supports three kinds of "extensions": plugins, sinks and hooks (deprecated):

* [**plugins**](https://github.com/nylonee/hangupsbot/wiki/Plugin-Authoring) extend bot commands 
  (i.e. `/bot <command>`) and allows custom triggers (e.g. `/me <command>`)
  * supports functionality previously reserved for *hooks*, adding specialised handlers 
    for message receiving, chat renaming, membership changes and message sending
  * examples/references:
    * [adding simple commands and custom triggers] 
      (https://github.com/nylonee/hangupsbot/blob/staging/hangupsbot/plugins/chance.py)
      : `/bot diceroll`, `/bot coinflip`, `/me rolls dice`, `/me flips a coin`
    * [adding commands with parameters]
      (https://github.com/nylonee/hangupsbot/blob/staging/hangupsbot/plugins/easteregg.py)
      : `/bot easteregg <parameters ...>`
    * [reading and writing user and conversation memory]
      (https://github.com/nylonee/hangupsbot/blob/staging/hangupsbot/plugins/example_memory.py)
    * [watching group chat renames]
      (https://github.com/nylonee/hangupsbot/blob/staging/hangupsbot/plugins/example_printrenames.py)
* [**sinks**](https://github.com/nylonee/hangupsbot/wiki/Sinks) (a.k.a. *receivers/listeners*), 
  are threaded web-servers that process requests from external sources such as GitHub, Gitlab, etc.
  * examples/references:
    * [sinks introduction for developers]
      (https://github.com/nylonee/hangupsbot/wiki/Sinks)
    * [guide to configuring gitlab push listener]
      (https://github.com/nylonee/hangupsbot/wiki/Sinks#gitlab-users-web-hook-sinkreceiver)
    * [guide to configuring google apps script listener]
      (https://github.com/nylonee/hangupsbot/wiki/Sinks#google-script-users-webhook-sink)
    * receive and post push events into a hangout from github webhook -
      https://github.com/nylonee/hangupsbot/blob/master/hangupsbot/sinks/github/simplepush.py
    * advanced: interbot-messaging (receive replies from Hubot) -
      https://github.com/nylonee/hangupsbot/blob/master/hangupsbot/sinks/hubotreceive/post.py    
* [**hooks**](https://github.com/nylonee/hangupsbot/wiki/Hooks) provide low-level 
  access to bot events such as when a chat is received, renamed, etc.
  * hooks are **DEPRECATED** - **recommend using plugins** instead as plugins are more flexible
    and portable; with identical or even better functionality
  * examples/references:
    * [hooks introduction for developers]
      (https://github.com/nylonee/hangupsbot/wiki/Hooks)
    * log all chat events into file -
      https://github.com/nylonee/hangupsbot/blob/master/hangupsbot/hooks/chatlogger/writer.py
    * advanced: interbot-messaging (sends chats to Hubot) -
      https://github.com/nylonee/hangupsbot/blob/master/hangupsbot/hooks/hubotsend/post.py