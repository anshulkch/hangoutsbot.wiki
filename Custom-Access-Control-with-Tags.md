Related articles:
* [Technical Reference: User & Conversation Tagging]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging) -
  also includes section on [tagging commands](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#basic-tag-manipulation) 
* Know the basics and want to modify the global behaviour of the tagging system?
  [Fully Customised Access Control]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Fully-Customised-Access-Control)

# Basic Access Control

Commands and users can be tagged - allowing bot administrators to grant/block access to specific commands.

Bot administrators are not subject to tag-based access control, as they will always bypass any tag checks.

## Default Configuration

With the default bot configuration, commands are automatically assigned preset tags, which can be immediately used to grant user access to admin-level commands or block user access to user-level commands.

With the default configuration, there is still a difference between user and admin commands that are automatically registered by loaded plugins. As before, user commands can be run by any user, and admin commands can only be executed by bot administrators. Now with the default tagging configuration, you can also:

* Block specific users from running specific user commands
* Grant specific users access to specific admin commands

This is made possible because the default configuration automatically registers preset tags for all loaded commands. The preset tags will be of the following pattern: `<plugin name>-<command name>` and `<plugin name>-<command access level>`. Thus, the user-level `ping` command would be auto-tagged as `basic-ping` and `basic-user`; whereas the admin-level `rename` command in the *default* plugin would be auto-tagged: `default-rename` and `default-admin`

To learn more about modifying the default preset patterns or switching it off entirely, please see [`plugins.tags.auto-register`](#pluginstagsauto-register)

Want further customisation or roll your own access control? There is an [article for that](https://github.com/hangoutsbot/hangoutsbot/wiki/Fully-Customised-Access-Control)

## Granting/Removing User Access

To grant access to a set of tagged commands, tag users with the matching tag(s):

```text
/bot tagset user <user id> default-rename

# grants access to admin-level /bot rename

/bot tagset user <user id> default-admin

# grants access to all admin-level commands in default plugin 
```

To remove user access that was granted from previous tagging:

```
/bot tagdel user <user id> default-rename

# removes tag "default-rename" from <user id>
# the tag and user must exist for this to work

/bot tagdel user <user id> default-admin

# removes tag "default-admin" from <user id>
# the tag and user must exist for this to work
```

Other advanced grant/block methods are detailed in the section:
* [Grant/block on a per-conversation basis]
  (#grantblock-per-conversation)
* [Explicitly deny command access]
  (#explicit-command-denial)

Command Reference: [Basic Tag Manipulation](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#basic-tag-manipulation)

# Advanced Access Control

## grant/block per-conversation

You can grant a per-conversation user tag:

``` 
/bot tagset convuser <conv id>|<user id> default-rename
```

To remove a per-conversation user tag:

```text
/bot tagdel convuser <conv id>|<user id> default-rename
```

Command Reference: [Basic Tag Manipulation](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#basic-tag-manipulation)

## match all tags instead of any tag

use a sublist inside the `commands_tagged` key for matching ALL specified tags e.g.

```text
"version" :
[ 
  "run-version", 
  [ "run-version-part-1", "run-version-part-2" ]
]

users who can run /bot version
* admins (always override tags)
* users tagged "run-version"
* users tagged "run-version-part-1" AND "run-version-part-2"
```

## explicit command denial

deny access to tagged commands by prefixing the tag with "!" e.g. `!run-version` - deny is 
  highest priority. you can change the prefix by specifying it in `config.json` key:
  `"commands.tags.deny-prefix"`. note: you cannot deny commands for admins, as 
  configured admins always bypass this setting

* obeys ANY-ALL matching
* this feature allows you to assign group/role-like tags (for multiple commands) and still 
  individually deny access to certain commands for some specific users under a group e.g.
  ```text
  commands_tagged: {
    "whereami": [ "run-whereami", "poweruser" ],
    "version": [ "run-version", "poweruser" ]
  }

  /bot tagset user 001 poweruser
  /bot tagset user 002 poweruser
  /bot tagset user 002 !run-whereami

  user 001 can execute: /bot whereami and /bot version
  user 002 can execute: /bot version 
  ```

## fully-customised access control

Please see the [separate article](https://github.com/hangoutsbot/hangoutsbot/wiki/Fully-Customised-Access-Control).

# Optional Configuration

## `plugins.tags.auto-register`

Automatically registers preset tags for all loaded commands. The default value for this setting when not set is boolean `true`, which will auto-tag all loaded commands with the following preset tag patterns:

* `{plugin}-{command}`
* `{plugin}-{type}`

Thus, user commands such as `ping` will be auto-tagged `basic-ping` and `basic-user`; whereas admin commands such as `leave` will be auto-tagged `default-leave` and `default-admin`.

The tag patterns can be overridden by specifying a list of tag patterns for `plugins.tags.auto-register`:

```json
"plugins.tags.auto-register": [ 
  "execute-{plugin}-{type}-{command}", 
  "all-{type}", 
  "everything" 
]
```

In the above example `ping` would receive 3 preset tags: `execute-basic-user-ping`, `all-user` and `everything`

Supported keywords for presets are as follow:

* `{plugin}` - the current plugin being loaded
* `{command}` - the actual command name
* `{type}` - the command type (user or admin)

Setting `"plugins.tags.auto-register": false` will prevent auto-registration of any presets.

**CAUTION:** The default setting with `"commands.tags.escalate": true` will make all commands accessible only to admins and users with the appropriate tags.

## `commands.tags.deny-prefix`

Modifies the prefix used for denying tagged command access. 

Default (when not set) is `"!"` 

## `commands.tags.escalate`

Changes the behaviour of how the bot handles tagged commands. Default (when not set) is boolean `false` - maintain the original access level of the tagged command - therefore, a user-level command will remain generally available to all users regardless of whether its been tagged or not. 

Setting this key to `"commands.tags.escalate": true` will make the bot raise (i.e. "escalate") the access level of any tagged command to admin-level. Thus, any user-level command that is tagged will automatically becomes available only to admins and users with the appropriate tags.