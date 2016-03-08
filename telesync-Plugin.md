Requires plugin: **telesync**

```
telesync
Synchronizes messages between Hangouts and Telegram 
```

This plugin can sync 1 Telegram group with 1 Hangouts group.

# Configuration

## 1. Basics

* Set ```"telegram_bot_api_key"``` in hangoutsbot config.json to Telegram Bot API key (see [Telegram Bot Guide](https://core.telegram.org/bots) to learn how to get your Telegram Bot API key). config.json should have a member like ```"telegram_bot_api_key": "TELEGRAM_BOT_API_KEY_HERE"```

* You need to add at least 1 Telegram bot admin in order to use syncs properly (non-admin users can't create syncs). To do that, open ```config.json``` (preferably in ```~/.local/share/hangupsbot``` ) and add your Telegram User ID into ```"telegram_admins":[]```. (eg. ```"telegram_admins":["999999999"]```) and restart the bot.

* You can add or remove more than one admins by editing ```config.json``` manually or using ```/addadmin``` and ```/removeadmin``` commands

* You need to disable privacy mode for Telegram Bot, otherwise bot can't read messages from Telegram groups hence making syncs useless (again, see [Telegram Bot Guide](https://core.telegram.org/bots))

## 2. Advanced
* Set ```"telesync_do_not_keep_photos"``` to ```false``` in config.json if you want to keep synced photos on server (where bot runs) after sync completed.

# Commands

## 1. Admin Commands

#### 1.a. Hangouts Bot Commands

* ```/bot telesync <Telegram group ID>``` Sets sync between Telegram Group with given Telegram Group ID and current Hangouts group (The Hangouts group where command issued). You can use ```/whereami``` command on Telegram group to learn groups Telegram chat id.

* ```/bot telesync``` Stops syncing groups. To restart sync, you need to use ```/bot telesync <Telegram group ID>``` command again

#### 1.b. Telegram Bot Commands

* ```/whereami``` Shows current chat's telegram id, just like hangoutsbot's ```/bot whereami``` command

* ```/setsyncho <Hangouts group ID>``` Sets sync between Hangouts Group with given Hangouts Group ID and current Telegram group (The Telegram group where command issued). You can use ```/bot whereami``` command on Hangouts group to learn groups Hangouts group id.

* ```/clearsyncho```  Stops syncing groups. To restart sync, you need to use ````/setsyncho <Hangouts group ID>``` command again

* ```/addadmin <Telegram User ID>``` Adds given Telegram user into Telegram Bot admins list

* ```/removeadmin <Telegram User ID>``` Removes given Telegram user from Telegram Bot admins list

## 2. User Commands

#### 1.a. Telegram Bot Commands

* ```/tldr``` Uses HangoutsBot's TLDR plugin, so TLDR plugin must me loaded to use this command. Also keeps synced groups tldr's synced. For more detailed info about how to use this command please see [TLDR Plugin](https://github.com/hangoutsbot/hangoutsbot/wiki/TLDR-Plugin)

* ```/whoami``` Gives user's telegram id. Only usable in a private chat with Telegram Bot.