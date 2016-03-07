Requires plugin: **telesync**

```
telesync
Synchronizes messages between Hangouts and Telegram 
```

This plugin can sync 1 Telegram group with 1 Hangouts group.

# Configuration

## 1. Basics

* Set ```"telegram_bot_api_key"``` in hangoutsbot config.json to Telegram Bot API key (see [Telegram Bot Guide](https://core.telegram.org/bots) to learn how to get your Telegram Bot API key). config.json should have a member like ```"telegram_bot_api_key": "TELEGRAM_BOT_API_KEY_HERE"```

## 2. Advanced
* Set ```"telesync_do_not_keep_photos"``` to ```false``` in config.json if you want to keep synced photos on server (where bot runs) after sync completed.

# Commands

All commands must be issues by Bot Admins.

## 1. Hangouts Bot Commands

* ```/bot telesync <Telegram group ID>``` Sets sync between Telegram Group with given Telegram Group ID and current Hangouts group (The Hangouts group where command issued). You can use ```/whereami``` command on Telegram group to learn groups Telegram chat id.

* ```/bot telesync``` Stops syncing groups. To restart sync, you need to use ```/bot telesync <Telegram group ID>``` command again

## 2. Telegram Bot Commands

* ```/whereami``` Shows current chat's telegram id, just like hangoutsbot's ```/bot whereami``` command

* ```/setsyncho <Hangouts group ID>``` Sets sync between Hangouts Group with given Hangouts Group ID and current Telegram group (The Telegram group where command issued). You can use ```/bot whereami``` command on Hangouts group to learn groups Hangouts group id.

* ```/clearsyncho```  Stops syncing groups. To restart sync, you need to use ````/setsyncho <Hangouts group ID>``` command again