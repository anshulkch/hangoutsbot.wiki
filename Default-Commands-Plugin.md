Requires plugin: **default**

All of these commands must be prefixed with `/bot` e.g. `/bot <command>`:

# User Commands

`echo [conv_id] <string anything>`
* Bot replies with `<string anything>` as the message.
* If [conv_id] is supplied, bot will attempt to send the message to that conversation.
* Spaces are allowed.

`echoparsed [conv_id] <string anything>`
* Bot replies with `<string anything>` as the message in a parsed format.
* If [conv_id] is supplied, bot will attempt to send the message to that conversation.
* Spaces are allowed.

`whoami`
* Bot replies with the current user information:
  * first name, nickname and `chat_id`, OR
  * full name and `chat_id`

# Admin-only Commands

`broadcast`
* Accepts sub-commands e.g. `/bot broadcast info`
  * `info`, shows message and target conversations
  * `message <message text>`, sets the message text to send
    * Note: Bot will not reply if the text is successfully set
  * `add [groups|ALL|<text>]`
    * `groups` adds all chats with more than 2 users
    * `ALL` adds all conversations the bot is participating in
      * IMPORTANT: This includes 1-to-1s, regardless of DNDs and opt-outs
    * any other `<text>` adds chats with partly-matching titles or exact chat id matches
  * `remove [all|<text>]`
    * `all` removes all conversations from the list
    * any other `<text>` removes chats with partly-matching titles or exact chat id matches
  * `NOW` sends the message to the target conversations - review the message and 
    conversation list with `/bot broadcast info` first!
* The message text and target conversations are not remembered through bot restarts.
* For sync rooms, you must manually add all sync rooms individually to the target list, as
  implicit message relaying is disabled for a broadcast.

`users`
* Bot lists all users in current conversation.
* List will contain user G+ profile link and email (if available).

`user <string name>`
* Bot searches for users whose names contain `<string name>` in internal user list.
* Spaces are not allowed.
* The bot will search all users in all participating conversations.

`hangouts`
* Bot lists all participating conversations with additional details.
* Legend: `c` = commands enabled; `f` = forwarding enabled; `a` = auto-replies.

`hangout <string fragment>`
* Bot lists conversations matching `fragment`
* List contains conversation names and ids

`rename <string title>`
* Bot renames the current conversation.
* Spaces in the title are allowed.
* Works with both 1-on-1 or group conversations.
* Note: 1-on-1 renames may not reflect their title properly on desktop clients.

`leave [<conversation id>]`
* Bot leaves the current hangout if `<conversation id>` not specified.

`quit`
* Kills the running bot process on the server with a disconnection.

`config get <key> [<subkey> [...]]`
* Bot reads config.json and displays contents of `config.<key>[.<subkey>...]`

`config set <key> [<subkey> [...]] "<value>"`
* Bot sets contents of `config.<key>[.<subkey>...]` to `<value>`
* `<value>` must be enclosed in double-quotes and is interpreted as JSON.
* Changes are saved instantly into `config.json`.
* WARNING: This command is low-level and can scramble the configuration.
* DEVELOPERS: This command is **DEPRECATED**

`config append <key> [<subkey> [...]] "<value>"`
* Bot appends <value> to list at `config.<key>[.<subkey>...]`
* `<value>` must be enclosed in double-quotes and is interpreted as JSON.
* Only works if the key pointed at is an actual list.
* Usually used to add administrator ids to `config.admins`
* WARNING: This command is low-level and can scramble the configuration.
* DEVELOPERS: This command is **DEPRECATED**

`config remove <key> [<subkey> [...]] "<value>"`
* Bot removes specified <value> from list at `config.<key>[.<subkey>...]`
* `<value>` must be enclosed in double-quotes and is interpreted as JSON.
* Only works if the key pointed at is an actual list.
* Usually used to remove administrator ids from `config.admins`
* WARNING: This command is low-level and can scramble the configuration.
* DEVELOPERS: This command is **DEPRECATED**

`reload`
* reloads `config.json` and `memory.json`
* useful only when files manually edited on running bot
* use sparingly as a debugging tool, editing these files directly
  are not recommended

`whereami`
* Bot replies with the conversation name and `conversation id`.