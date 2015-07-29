Allow only admins and authorised users (*botkeepers*) to add the bot into a 
  group conversation.

# Default Behaviour

When this plugin is active, the bot will actively refuse to join an existing
  group conversation if an unauthorised user adds it to a conversation.

If added into a conversation, it will warn the user adding it, then 
  leave the conversation.

Note: In this mode, it is still possible to bypass the check by creating a new
  group conversation, and adding the bot as part of the initial list of users.

## Strict Behaviour

If `config.strict_botkeeper_check` is set to `true` (default: `false`), the 
  bot will also check any conversations it is participating in, every 60 seconds 
  or when a message is received, to determine the presence of a *botkeeper*.

If a *botkeeper* (admin or authorised user) cannot be found, it will send a 
  warning, and then leave the conversation.

Enabling this mode will effectively only make the bot available to conversations
  which has at least one admin or one botkeeper present in the user list.

# Adding and Removing Botkeepers

`/bot allowbotadd <user chat id>`
* adds the specified user as a botkeeper

`/bot removebotadd <user chat id>`
* removes the specified user as a botkeeper
* WARNING: removing a botkeeper may cause the bot to leave conversations 
  where no admin or another botkeeper is present

# Tag Support

Supports **per-user** tag: 
* `botkeeper` 

 


