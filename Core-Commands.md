Framework 2.7+ introduces the concept of **core plugins**. These are system plugins that are always loaded when the bot is initialised. This provides a richer starting command set. This section lists these in-built commands with relevant links:

# Basic Commands

Registered in system plugin: `commands.basic`

`help`

* Bot lists all available commands in a private message with the user
* The available commands list may differ from conversation-to-conversation depending on configured access controls

`locale <language code>`

* Temporarily switches the bot language to a supported language from the [translation project](https://github.com/hangoutsbot/hangoutsbot-locales)
* Resets to English (untranslated) on bot restart

`optout`

* Toggles opt-in/opt-out of advanced bot features
* Works by making existing 1-on-1 chat with the specific user invisible to the bot
  * Bot will continue responding to the user in a group chat, but any feature/plugin which requires a 1-on-1 chat is effectively disabled when toggled ON
* Sending a private message to the bot when you are opted-out will automatically toggle opt-out OFF

`ping`

* Bot replies with a `pong`

`plugininfo [<search string>]`

* Bot outputs plugin details, filtered by the optional `<search string>`
* Details include: plugin module name; list of register user, admin and tagged commands; registered handlers; and shared objects

`version`

* Bot replies with the version number of the framework

# CONVID Commands

Registered in system plugin: `commands.convid`

Please see: [CONVID Commands](https://github.com/hangoutsbot/hangoutsbot/wiki/CONVID-Commands)

# Permamem Commands

Registered in system plugin: `commands.permamem`

Please see: [Permamem Diagnostics & Repair Commands](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-Permanent-Memory-(permamem)#permamem-diagnostics--repair)

# Tagging Commands

Registered in system plugin: `commands.tagging`

Please see: [Basic Tag Manipulation](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#basic-tag-manipulation)
