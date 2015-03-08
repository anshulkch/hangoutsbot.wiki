Requires plugin: **default**

All of these commands must be prefixed with `/bot` e.g. `/bot <command>`:

# User Commands

`echo <string anything>`
* Bot replies with `<string anything>` as the message.
* Spaces are allowed.

`whoami`
* Bot replies with the current user information:
  * first name, nickname and `chat_id`, OR
  * full name and `chat_id`

# Admin-only Commands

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