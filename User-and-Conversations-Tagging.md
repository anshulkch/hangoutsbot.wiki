Tagging allows arbitrary string tokens, otherwise known as "tags", to be attached to users and conversations.

Tags are used to...
* [Enable/disable special plugin behaviours](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-Tags-List)
* **[ ver >= 2.7 ]** Provide [fine-grained access controls to plugins and loaded commands]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Access-Control-with-Tags)
* **[ ver >= 2.7 ]** [Retrieve list of conversations with matching tags](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-Permanent-Memory-(permamem)#retrieving-and-filtering-the-conversations-catalog)

# Tag Scopes

The tagging backend supports 3 scopes of tagging:
* **per-conversation** tagging: tag any conversation
* **per-user** tagging: tag any user
* **_per-conversation-user-override_** tags: tag any user for a specific conversation - the tags only applies to 
  the user in that specific conversation, otherwise global per-user tags will be used
  * **Important:** Tags assigned via per-conversation-user-override will supersede any per-user tags that 
    the user might have globally, when inside the specified conversation.

# Basic Tag Manipulation

**[ ver < 2.7 ]** Requires plugin: **unittest_tags**, **[ ver >= 2.7 ]** no plugin dependency

This section lists common tasks that can be performed with tag-related `/bot` commands.

## add single tag

`tagset <"conv"|"user"|"convuser"> <id> <tag>`

* Adds <tag> to specified `conv`ersation or `user` <id>
* If `convuser` is specified, then <id> must be of format: `<conv id>|<user id>` - this creates a 
  **per-conversation-user-override** - the tag will only apply to the user when the user is in the 
  specified conversation
  * `convuser` tags always override any global user tags
  *  **[ ver >= 2.7 ]** `<conv id>` supports wildcard types `GROUP` and `ONE_TO_ONE`, which matches any 
    group chat or the user's one-to-one conversation with the bot, respectively. Additionally  the `*` 
    wildcard is supported in `<user id>`, which matches any user in the given conversation. 
    These wildcards can be combined with each other e.g. `ONE_TO_ONE:*` matches all users in their 
    one-to-one conversations.
* **[ ver >= 2.7 ]** Allowed characters in `<tag>`: letters, numbers, underscore `_`, dash `-` and the [deny prefix](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#commandstagsdeny-prefix) (default: `!`) 
* Usage examples:

  ```text
  /bot tagset user 100000000000000000000 user-tag
  /bot tagset conv AAAAAAAAAAAAAAAAAAAAAAAAAA conv-tag
  /bot tagset convuser 
      AAAAAAAAAAAAAAAAAAAAAAAAAA|100000000000000000000 
      user-tag-in-conv
  ```

---

## remove single tag

`tagdel <"conv"|"user"|"convuser"> <id> <tag>`

* Removes <tag> from specified `conv`ersation or `user` <id>
* If `convuser` is specified, then <id> must be of format: `<conv id>|<chat id>` - this removes a 
  **per-conversation-user-override**
* Usage examples:

  ```text
  /bot tagdel user 100000000000000000000 user-tag
  /bot tagdel conv AAAAAAAAAAAAAAAAAAAAAAAAAA conv-tag
  /bot tagdel convuser 
      AAAAAAAAAAAAAAAAAAAAAAAAAA|100000000000000000000 
      user-tag-in-conv
  ```

---

## batch tags removal

```
tagspurge <"user"|"conv"|"convuser"|"tag"|"usertag"|"convtag"> <id|"ALL">
```

* Purge bot memory of specified object type identified by `<id>`, or everything if `ALL` specified -
  **HANDLE WITH CARE!**
* Types:
  * `user` will purge both global per-user tags **and** per-conversation-user-overrides
  * `conv` will **not** purge per-conversation-user-overrides
  * `tag` will purge matching tags in users, conversations and per-conversation-user-overrides - use `usertag`
    and `convtag` if you only intend to purge one or the other
  * `ALL` must be specified in ALL-CAPS and will clear all objects of the specified type

---

## view applicable command tags

**[ ver >= 2.7 ]**

`tagscommand <command name>`

* Outputs all applicable tags for specified `<command name>`, also indicates the tag definition source (i.e. from plugin, global or per-conversation configuration)
* More complete than `/bot plugininfo` from [Basic Commands](https://github.com/hangoutsbot/hangoutsbot/wiki/Core-Commands#basic-commands), as this command also detects and list tag definitions registered via [`config["commands_tagged"]`](https://github.com/hangoutsbot/hangoutsbot/wiki/Configuration#commands_tagged)
* Useful for bot administrators who need to assign [command access rights to users](https://github.com/hangoutsbot/hangoutsbot/wiki/Access-Control-with-Tags)

---

## view active user tags

`tagsuser <user id> [<conv id>]`

* Outputs all applicable tags for `<user id>` for specified `<conv id>` or globally - the extra
  context of `<conv id>` is important, as a user may have an active **per-conversation-user-override**,
  which can override global tags

---

## user list with active tags

`tagsuserlist <conv id> [<tag> [<tag>] ...]`

* Returns a list of all user ids and any active tags for `<conv id>`, filtered by `<tag>` if supplied -
  if multiple `<tag>` parameters are supplied, then the user must have all matching `<tag>` items.

---

## view raw tags

`tagindexdump`

* Dumps the state of `bot.tags.indices`, mainly for debugging

---

# Framework Documentation 

The framework exposes the `bot.tags` object for use by plugins.

## `bot.tags`

All tagging functions are available from the `bot.tags` object.

### add a tag

```
bot.tags.add("<type>", "<id>", "<tag>"
```

* `<type>` can be string `"user"`, `"conv"`, or `"convuser"`:
  * `user` adds a **global per-user** `<tag>`
  * `conv` adds a **global per-conversation** `<tag>`
  * `convuser` adds a **per-conversation-user-override** `<tag>`
    * `<id>` must be format `convid|userid` e.g. `XYZ|123`
    *  **[ ver >= 2.7 ]** `<conv id>` supports wildcard types `GROUP` and `ONE_TO_ONE`, which matches any 
       group chat or the user's one-to-one conversation with the bot, respectively. Additionally  the `*` 
       wildcard is supported in `<user id>`, which matches any user in the given conversation. 
       These wildcards can be combined with each other e.g. `ONE_TO_ONE:*` matches all users in their 
       one-to-one conversations.
* returns `True` on successful removal, `False` if nothing is written to storage
* exception handling:
  * raises `TypeError` if unrecognised tag type (not `user`, `conv` or `convuser`)
  * raises `ValueError` if `convid`, `userid` does not exist
* used in `/bot tagset ...`

### remove a tag

```
bot.tags.remove("<type>", "<id>", "<tag>")
```

* `<type>` can be string `"user"`, `"conv"`, or `"convuser"`:
  * `user` removes a **global per-user** `<tag>`
  * `conv` removes a **global per-conversation** `<tag>`
  * `convuser` removes a **per-conversation-user-override** `<tag>`
    * `<id>` must be format `convid|userid` e.g. `XYZ|123`
* `<id>` and `<tag>` must match an existing entry type to remove
* returns `True` on successful removal, `False` if nothing is written to storage
* exception handling:
  * raises `TypeError` if unrecognised tag type (not `user`, `conv` or `convuser`)
  * raises `ValueError` if `convid`, `userid` does not exist
* used in `/bot tagdel ...`

### batch remove various tag types

```
bot.tags.purge(<type>, <id|"ALL">)
```

* `type` can be string `"user"`, `"conv"`, `"convuser"`, `"tag"`, `"usertag"`, or `"convtag"`:
  * `user` will purge both global per-user tags **and** per-conversation-user-overrides
  * `conv` will **not** purge per-conversation-user-overrides
  * `tag` will purge matching tags in users, conversations and per-conversation-user-overrides - use `usertag`
     and `convtag` if you only intend to purge one or the other
  * `ALL` must be specified in ALL-CAPS and will clear all objects of the specified `<type>` 
* exception handling:
  * raises `TypeError` if unrecognised tag type (not `user`, `conv` or `convuser`)
  * raises `ValueError` if a `convid`, `userid` does not exist
* used in `/bot tagspurge ...`

### retrieve active tags for user and conversation

```
bot.tags.useractive("<user id>", ["<conv id>"])
```

 * return list of active tags for specified `<user id>`, or empty list
 * supplying `<conv id>` takes advantage of any **per-conversation-user-override** set
   for the `<user id>` and `<conv id>` and is **highly-recommended**
   * if no `<conv id>` is supplied, only the user's global tags (if any) will be returned
 * used in `/bot tagsuser ...`

### retrieve users list with tags (with filter)

```
bot.tags.userlist("<conv id>", [[tags]])
```

* returns dict of participating users to tag list (`<chat id>` to `[tags]`), or empty dict
* supply optional list of tags to filter the list  - if tag list supplied, user must have all specified tags
* used in `/bot tagsuserlist ...`

## `bot.tags.indices`

The bot stores an in-memory index of tags-to-objects and objects-to-tags. This enables fast lookups instead of having to iterate through large list of users and conversations when seeking a tag or vice-versa. The in-memory index has the following keys:

```
* `bot.tags.indices["user-tags"]`
* `bot.tags.indices["tag-users"]`
* `bot.tags.indices["conv-tags"]`
* `bot.tags.indices["tag-convs"]` 
```

**These keys should not be modified directly.** Instead, they are manipulated via internal functions `bot.tags.add_to_index()` and `bot.tags.remove_from_index()`. In most cases plugin developers will not have to directly manipulate or access the index. This index is refreshed from `memory.json` on every bot restart and is kept up-to-date automatically by the tagging backend.

## Plugin Source Examples

To help plugin developers implement tagging support into their code while maintaining support for legacy/original management commands and configuration methods, here are some links with a short description on what was was done:

* `bot.tags.userlist` used to retrieve list of users with a specific tag:
  * https://github.com/hangoutsbot/hangoutsbot/blob/10bcfbbe06ab116c23ea4f749f018d05c36b5821/hangupsbot/plugins/monitoradds.py#L37
  * https://github.com/hangoutsbot/hangoutsbot/blob/10bcfbbe06ab116c23ea4f749f018d05c36b5821/hangupsbot/plugins/restrictedadd.py#L29
* `bot.tags.useractive` used to check whether a specific user in a conversation has a specific tag:
  * https://github.com/hangoutsbot/hangoutsbot/blob/10bcfbbe06ab116c23ea4f749f018d05c36b5821/hangupsbot/plugins/autoreply.py#L16