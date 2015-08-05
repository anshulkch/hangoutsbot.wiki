**WORK IN PROGRESS**

Please see the open [Pull Request](https://github.com/hangoutsbot/hangoutsbot/pull/293) for updates

# Configuration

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