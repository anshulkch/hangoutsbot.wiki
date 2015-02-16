Requires plugin: **mentions**

# Admins: Configuration

`mentionquidproquo`
* default: `true`
* only users who have already initiated a 1-on-1 dialog with the bot will be
  able to use @mentions and alert other users

`mentionerrors`
* default: `false`
* outputs any problems with a @mention to the current conversation
* verbose output and should only be used for debugging
* alternative is to use `/bot mention <name-fragment> test`
  (see bot command below)

`mentionall`
* default: `true`
* enables/disables @all for mentions
* when set to `false`, admins and chat ids listed in `mentionallwhitelist`
  can still use **@all**
* users who are blocked from using @mentions (`mentionall == false`;
  not an admin; not whitelisted) will be notified privately if the bot
  already has a 1-on-1 with them

`mentionallwhitelist`
* default: `[]`
* allow listed chat_ids to use @all in mentions regardless of
  global/per-conversation `mentionall` setting