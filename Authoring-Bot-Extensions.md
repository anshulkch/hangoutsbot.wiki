As of 2.4+, the bot supports two kinds of "extensions": plugins and sinks:

* [**plugins**](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring) extend bot commands 
  (i.e. `/bot <command>`) and allows custom triggers (e.g. `/me <command>`)
  * supports functionality previously reserved for *hooks*, adding specialised handlers 
    for message receiving, chat renaming, membership changes and message sending
  * examples/references:
    * **Article:** **[ ver >= 2.7 ]** [Access Control with Tags]
      (https://github.com/hangoutsbot/hangoutsbot/wiki/Access-Control-with-Tags)
    * **Developer Article:** [Plugin Authoring for 2.4 and above]
      (https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above))
      * **Developer Article:** [Migrating older plugins for 2.4 and above]
        (https://github.com/hangoutsbot/hangoutsbot/wiki/Migrating-Pre-2.4-Plugins)
    * **chance** plugin: [adding simple commands and custom triggers] 
      (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/plugins/chance.py)
      : `/bot diceroll`, `/bot coinflip`, `/me rolls dice`, `/me flips a coin`
    * **easteregg** plugin: [adding commands with parameters]
      (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/plugins/easteregg.py)
      : `/bot easteregg <parameters ...>`
    * example plugin: [reading and writing user and conversation memory]
      (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/plugins/_example_memory.py)
    * example plugin: [watching group chat renames]
      (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/plugins/_example_printrenames.py)
    * example plugin: [monitoring users joining and leaving chat]
      (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/plugins/_example_watchmembers.py)
    * **unittest_statusevents** plugin: [monitoring user typing and watermark (last read) update]
      (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/plugins/unittest_statusevents.py)
    * **humor_hangoutcalls** plugin: [detecting start and end of video/voice call] 
      (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/plugins/humor_hangoutcalls.py)
    * using the [**webbridge** class]
        (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/webbridge/__init__.py) 
      as a base for building plugins that communicate with other web-based services 
      such as the [webbridge_hubot plugin]
        (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/plugins/webbridge_hubot.py), 
      which essentially [extends hangoutsbot]
        (https://github.com/hangoutsbot/hangoutsbot/wiki/Hubot-Integration) 
      with [HUBOT](https://hubot.github.com/) commands
    * using the [**threadmanager** class]
        (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/threadmanager.py)
      to periodically run commands such as updating the bot's watermark in the [botalive plugin]
        (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/plugins/botalive.py)
* [**sinks**](https://github.com/hangoutsbot/hangoutsbot/wiki/Sinks) (a.k.a. *receivers/listeners*), 
  are threaded web-servers that process requests from external sources such as GitHub, Gitlab, etc.
  * examples/references:
    * [sinks introduction for developers]
      (https://github.com/hangoutsbot/hangoutsbot/wiki/Sinks)
    * **[OUTDATED/DEPRECATED]** [guide to configuring gitlab push listener]
      (https://github.com/hangoutsbot/hangoutsbot/wiki/Sinks-(2.3.4-and-below)#gitlab-users-web-hook-sinkreceiver)
    * **[OUTDATED/DEPRECATED]** [guide to configuring google apps script listener]
      (https://github.com/hangoutsbot/hangoutsbot/wiki/Sinks-(2.3.4-and-below)#google-script-users-webhook-sink)
    * **[OUTDATED/DEPRECATED]** source code: [receive and post push events into a hangout from github webhook]
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/sinks/github/simplepush.py)
    * **[OBSOLETE/REMOVED]** ~~source code: [interbot-messaging (receive replies from Hubot)]
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/sinks/hubotreceive/post.py)
      (advanced)~~

# Obsolete/Deprecated

These items are preserved for record-keeping purposes.

* [**hooks**](https://github.com/hangoutsbot/hangoutsbot/wiki/Hooks) provide low-level 
  access to bot events such as when a chat is received, renamed, etc.
  * hooks are **DEPRECATED** - **recommend using plugins** instead as plugins are more flexible
    and portable; with identical or even better functionality
  * examples/references:
    * [hooks introduction for developers]
      (https://github.com/hangoutsbot/hangoutsbot/wiki/Hooks)
    * **[OBSOLETE/REMOVED]** ~~source code: [log all chat events into file]
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/hooks/chatlogger/writer.py)~~
    * **[OBSOLETE/REMOVED]** ~~source code: [interbot-messaging (sends chats to Hubot)]
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/hooks/hubotsend/post.py)
      (advanced)~~