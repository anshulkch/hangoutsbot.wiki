This page deals with methods to customise [[Access Control with Tags]]

It consist of reference documentation on related [[Customising-Access-Control#configuration|<code>config.json</code> keys]], as well as a [[Customising-Access-Control#rolling-your-own-access-control|guide to rolling your own access control sytem]] from scratch - this is considered an advanced topic and some advanced planning and thought is most definitely required.

== Configuration ==

This section list all <code>config.json</code> keys that are related to [[Access Control with Tags]]

=== commands_admin ===

Makes listed commands admin-only, ignoring plugin settings

This key is supported as a '''[[Configuration#conversations|per-conversation setting]]'''

In the following example, <code>ping</code> and <code>echo</code> are originally user-level commands which have been made admin-only, and <code>whereami</code> remains unchanged as an admin-level command:

```json
"commands_admin": ["ping", "echo", "whereami"]
```

Setting this key to <code>"commands_admin": true</code> makes ALL loaded commands admin-only

=== commands_tagged ===

Add additional custom tags to commands. This key is not set by default.

This key is supported as a '''[[Configuration#conversations|per-conversation setting]]'''

General format is a <code>{dictionary}<code> with command names as keys and tag list as corresponding values:

```text
"commands_tagged": {
  "whereami" : [
    "group-a",
    "group-b",
    "xyz"
  ]
}

# matches ANY tag: "group-a", "group-b" OR "xyz"
```

Also supports [[Custom-Access-Control-with-Tags#match-all-tags-instead-of-any-tag|matching ALL tags]]:

```text
"commands_tagged": {
  "version" : [
    [ "group-a", "group-b" ],
    "xyz"
  ]
}

# must match BOTH "group-a" AND "group-b", OR "xyz"
```

If [[Customising-Access-Control#pluginstagsauto-register|<code>plugins.tags.auto-register</code>]] is activated, preset tags will be '''combined''' with any other tags specified in this key.

Note: Tags registered via this key will show up in [[Users-and-Conversations-Tagging#view-applicable-command-tags|<code>/bot tagscommand &lt;command name&gt;</code>]] but not in [[Core-Commands#display-plugin-info|<code>/bot plugininfo</code>]]

=== commands_user ===

Makes listed commands available to users and all other unlisted commands admin-only,  ignoring plugins settings

This key is supported as a '''[[Configuration#conversations|per-conversation setting]]'''

In the following example, only <code>help</code>, <code>whoami</code>, <code>whereami</code> and <code>optout</code> will be commands available to users:

```json
"commands_user": ["help", "whoami", "whereami", "optout"]
```

Setting this key to <code>"commands_user": true</code> makes ALL loaded commands available to ALL users - except if [[Customising-Access-Control#commands_admin|<code>"commands_admin": true</code>]] - the latter has higher priority

=== commands.tags.deny-prefix ===

Modifies the prefix used for [[Access-Control-with-Tags#explicit-command-denial|denying access to a tagged command]]

Default (when not set) is <code>!</code>

=== commands.tags.escalate ===

Changes the behaviour of how the bot handles tagged commands.
Default (when not set) is boolean <code>false</code>, which maintains the original access level of the tagged command.
Therefore, a user-level command will remain generally available to all users regardless of whether its been tagged or not.

Setting this key to <code>"commands.tags.escalate": true</code> will make the bot raise (i.e. "escalate") the access level of any tagged command to admin-level.
Thus, any user-level command that is tagged will automatically becomes available only to admins and users with the appropriate tags.

=== `plugins.tags.auto-register ===

Automatically registers preset tags for all loaded commands.
The default value for this setting when not set is boolean <code>true</code>, which will auto-tag all loaded commands with the following preset tag patterns:

* <code>{plugin}-{command}<code>
* <code>{plugin}-{type}</code>

Thus, user commands such as <code>ping</code> will be auto-tagged <code>basic-ping</code> and <code>basic-user</code>; whereas admin commands such as <code>leave</code> will be auto-tagged <code>default-leave</code> and <code>default-admin</code>

The tag patterns can be overridden by specifying a list of tag patterns for <code>plugins.tags.auto-register</code>:

```json
"plugins.tags.auto-register": [ 
  "execute-{plugin}-{type}-{command}", 
  "all-{type}", 
  "everything" 
]
```

In the above example <code>ping</code> would receive 3 preset tags: <code>execute-basic-user-ping</code>, <code>all-user</code> and <code>everything</code>

Supported '''named presets''' are as follow:

* <code>{plugin}</code> - the current plugin being loaded
* <code>{command}</code> - the actual command name
* <code>{type}</code> - the command type (user or admin)

Setting <code>"plugins.tags.auto-register": false</code> will prevent auto-registration of any presets.

'''CAUTION:''' The default setting with <code>"commands.tags.escalate": true</code> will make all commands accessible only to admins and users with the appropriate tags.

== Rolling your own access control ==

Here is a step-by-step guide:

# Determine your base access-levels with either <code>commands_admin</code> or <code>commands_users</code> (note: treat these keys as mutually exclusive):
#* <code>"commands_admin": true</code> makes all commands admin-only ('''very restrictive''')
#* <code>"commands_user": true</code> makes all commands available to all users ('''very permissive''')
#* <code>"commands_user": [ <commands list> ]</code> makes listed commands available to all users ('''whitelist''')
#* <code>"commands_admin": [ <commands list> ]</code> makes listed commands admin-only ('''blacklist''')
#* leaving both unset will use plugin-determined access levels for commands ('''default''')
# With <code>plugins.tags.auto-register</code>, determine whether you want to use system presets, or roll your own access control from a blank slate:
#* Leaving <code>plugins.tags.auto-register</code> as the default (unset) or <code>"plugins.tags.auto-register": true</code> will automatically register a unique tag for every command - these tags will be combined with any tags that you set in <code>config["commands_tagged"]<code> ('''with preset tags''')
#* <code>"plugins.tags.auto-register": false</code> will require you to define own tags in <code>config["commands_tagged"]</code> ('''custom tags''')
# Use <code>commands.tags.escalate</code> to determine how the bot will treat tagged commands:
#* <code>"commands.tags.escalate": true</code> will make tagged user commands available only to admins and users with the correct set of matching tags ('''conservative tagging''') - setting is suitable for maintaining restrictive control over tagged commands (since any tagged command is automatically promoted to admin-level access)
#*: '''CAUTION:''' Using this together with <code>plugins.tags.auto-register</code> unset or <code>"plugins.tags.auto-register": true</code> will cause every command to be promoted to admin-level, thus barring untagged users from accessing any command whatsoever unless explicitly granted access. 
#* <code>"commands.tags.escalate": false</code> or unset will leave user commands still available to untagged users ('''flexible tagging''') - this setting is suitable if you prefer users having closer to default access for most user-level commands and intend to only selectively block/ban a small portion of users from using some commands with "deny tags"
# Use <code>commands_tagged</code> to assign specific tags to desired commands:
#* <code>"commands_tagged: [ <command list> ]"</code> allows you to assign tags to user and admin commands
#*: reminder: assigning tags for a user command when <code>"commands.tags.escalate": true</code> will automatically convert the user command into an admin command

=== Example Recipes ===

Available as a [[Role-Based-Access-System-Discussion#some-recipes-for-access-levels|discussion page]]