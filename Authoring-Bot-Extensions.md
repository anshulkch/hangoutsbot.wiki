As of 2.4, the bot supports two kinds of "extensions": plugins and sinks:

* [**plugins**](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring) extend bot commands 
  (i.e. `/bot <command>`) and allows custom triggers (e.g. `/me <command>`)
  * supports functionality previously reserved for *hooks*, adding specialised handlers 
    for message receiving, chat renaming, membership changes and message sending
  * examples/references:
    * [plugin authoring for developers]
      (https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring)
    * plugin: [adding simple commands and custom triggers] 
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/plugins/chance.py)
      : `/bot diceroll`, `/bot coinflip`, `/me rolls dice`, `/me flips a coin`
    * plugin: [adding commands with parameters]
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/plugins/easteregg.py)
      : `/bot easteregg <parameters ...>`
    * example plugin: [reading and writing user and conversation memory]
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/plugins/example_memory.py)
    * example plugin: [watching group chat renames]
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/plugins/example_printrenames.py)
    * see `_handle_syncrooms_membership_change` in [syncrooms plugin] 
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/plugins/syncrooms.py)
      for how to watch for users joining and leaving a group chat
    * handling user typing and watermark (last read) update is demonstrated 
      in the **unittest_statusevents** plugin
    * handling video/voice calls is demonstrated in the **humor_hangoutcalls** plugin
    * using the [**webbridge**]
        (https://github.com/hangoutsbot/hangoutsbot/blob/staging/hangupsbot/webbridge/__init__.py) 
      feature for two-way communication with [HUBOT](https://hubot.github.com/), essentially
      [extending hangoutsbot with HUBOT commands]
        (https://github.com/hangoutsbot/hangoutsbot/wiki/Hubot-Integration) 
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
    * source code: [log all chat events into file]
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/hooks/chatlogger/writer.py)
    * **[OBSOLETE/REMOVED]** ~~source code: [interbot-messaging (sends chats to Hubot)]
      (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/hooks/hubotsend/post.py)~~
      (advanced)