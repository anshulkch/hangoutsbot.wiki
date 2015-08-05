**WORK IN PROGRESS**

Please see the open [Pull Request](https://github.com/hangoutsbot/hangoutsbot/pull/293) for updates

# Basic Access Control

**TBD**

# Advanced Access Control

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

## deny command access to specific user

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
