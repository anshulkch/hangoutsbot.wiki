Requires plugin: **mentions**

# User: Commands

All of these commands must be prefixed with `/bot` e.g. `/bot <command>`

`pushbulletapi <apikey|false|0|-1>`
* Sets/unsets the pushbullet api key for current user.
* When user is @mentioned, bot will alert user through PushBullet.
* If the push fails, bot will revert to normal hangouts-based alert.
* `false`, `0` or `-1` Disables pushbullet integration for current user.

`dnd`
* Toggles global DND (Do Not Disturb) for current user.
* Bot will message user whether DND is toggled on or off.
* User will not receive alerts for @mentions.

`setnickname <nickname>`
* Bot sets the nickname for the current user
* `/whoami` will return the current nickname
* Call it again to re-set the `<nickname>` as preferred

`mention <name fragment> [test]`
* Alias for @<name fragment>.
* Triggers the same mechanism for @mentions.
* `<name fragment>` cannot contain spaces.
* Adding optional second parameter `test` will show additional log information
  inside the current conversation when attempting to alert users. This
  can be used to check for any @mention errors with specific users.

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