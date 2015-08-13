Framework 2.7+ introduces the concept of **system plugins**. These are "core" plugins that are always loaded when the bot is initialised. This provides a richer starting command set. This section lists these in-built commands with relevant links:

# Basic Commands

Registered in system plugin: `commands.basic`

## getting help

`help [<command name>]`

* This command is usually available to all users
* Without `<command name>`, the bot will list all available commands in a private message with the user
  * **[ ver >= 2.7 ]** The available commands list may differ from conversation-to-conversation depending on configured [access controls](https://github.com/hangoutsbot/hangoutsbot/wiki/Access-Control-with-Tags)
* When a `<command name>` is supplied, the bot will try and retrieve any available command-specific help
* **[ ver >= 2.7 ]** An `impersonate` sub-command is available for [configured bot administrators](https://github.com/hangoutsbot/hangoutsbot/wiki/Configuration#admins) to impersonate another user in other conversations to see what commands are available to them - this subcommand is useful for diagnostics and **cannot be used** to run other commands under a different identity. Usage: `/bot help impersonate <user id> [<conv id>]`

## switching language

`locale <language code>`

* This command is usually available only to admins
* Temporarily switches the bot language to a supported language from the [translation project](https://github.com/hangoutsbot/hangoutsbot-locales)
* Resets to English (untranslated) on bot restart

## stop using bot features

`optout`

* This command is usually available to all users
* Toggles opt-in/opt-out of advanced bot features
* Works by making existing 1-on-1 chat with the specific user invisible to the bot
  * Bot will continue responding to the user in a group chat, but any feature/plugin which requires a 1-on-1 chat is effectively disabled when toggled ON
* Sending a private message to the bot when you are opted-out will automatically toggle opt-out OFF

## checking the bot is running

`ping`

* This command is usually available to all users
* Bot replies with a `pong`

## display plugin info

`plugininfo [<search string>]`

* This command is usually available only to admins
* Bot outputs plugin details, filtered by the optional `<search string>`
* Details include: plugin module name; list of register user, admin; registered handlers; and shared objects
  * **[ ver >= 2.7 ]** Also lists [tagged commands](https://github.com/hangoutsbot/hangoutsbot/wiki/Access-Control-with-Tags) if auto-registered via [`config["plugins.tags.auto-register"]`](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#pluginstagsauto-register) and/or the [plugin itself](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)#tags-registration-optional). Does not include tags that were registered via [`config["commands_tagged"]`](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#commands_tagged). To see all tags that are associated with a command, use [`tagscommand`](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference%3A-User-and-Conversation-Tagging/#view-applicable-command-tags)

## getting bot version

`version`

* This command is usually available to all users
* Bot replies with the version number of the framework

# CONVID Commands

Registered in system plugin: `commands.convid`

Please see: [CONVID Commands](https://github.com/hangoutsbot/hangoutsbot/wiki/CONVID-Commands)

# Permamem Commands

Registered in system plugin: `commands.permamem`

Please see: [Permamem Diagnostics & Repair Commands](Permanent-Memory#permamem-diagnostics--repair)

# Tagging Commands

Registered in system plugin: `commands.tagging`

Please see: [Basic Tag Manipulation](Users-and-Conversations-Tagging#basic-tag-manipulation)

# Logger to Chat Message Commands

Registered in system plugin: `commands.loggertochat`

Please see: [commands list](https://github.com/hangoutsbot/hangoutsbot/wiki/Logger-to-Chat-Message#commands)