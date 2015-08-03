# HOWTO: Custom Access Control

1. Determine your base access-levels with either `commands_admin` or `commands_users` (note: treat these keys
   as mutually exclusive):
   * `"commands_admin": true` makes all commands admin-only (**very restrictive**)
   * `"commands_user": true` makes all commands available to all users (**very permissive**)
   * `"commands_user": [ <commands list> ]` makes listed commands available to all users (**whitelist**)
   * `"commands_admin": [ <commands list> ]` makes listed commands admin-only (**blacklist**)
   * leaving both unset will use plugin-determined access levels for commands (**default**)
2. With `plugins.tags.auto-register`, determine whether you want to use system presets, or roll your own 
   access control from a blank slate:
   * Leaving `plugins.tags.auto-register` as the default (unset) or `"plugins.tags.auto-register": true` will
     automatically register a unique tag for every command - these tags will be combined with any tags that
     you set in `config["commands_tags"]` (**with preset tags**)
   * `"plugins.tags.auto-register": false` will require you to define own tags in `config["commands_tags"]`
     (**custom tags**)
3. Use `commands.tags.escalate` to determine how the bot will treat tagged commands:
   * `"commands.tags.escalate": true` will make tagged user commands available only to admins and users with
     the correct set of matching tags (**conservative tagging**) - setting is suitable for maintaining 
     restrictive control over tagged commands (since any tagged command is automatically promoted
     to admin-level access)
     * **CAUTION:** Using this together with `plugins.tags.auto-register` unset or 
       `"plugins.tags.auto-register": true` will cause every command to be promoted to admin-level, thus 
       barring untagged users from accessing any command whatsoever unless explicitly granted access. 
   * `"commands.tags.escalate": false` or unset will leave user commands still available to untagged users
     (**flexible tagging**) - this setting is suitable if you prefer users having closer to default access 
     for most user-level commands and intend to only selectively block/ban a small portion of users from 
     using some commands with "deny tags"
4. Use `commands_tags` to assign specific tags to desired commands:
   * `"commands_tags: [ <command list> ]"` allows you to assign tags to user and admin commands - reminder: 
     assigning tags for a user command when `"commands.tags.escalate": true` will automatically convert 
     the user command into an admin command

# Some Recipes for Access Levels

**Note: Admins can always run all commands**

## Default (base `config.json`)

* Basically, the starting configuration for new bots
* Users can run any plugin-determined user command
* No tagging - tagged users will have same access as untagged users

## Default with Flexible Tagging

```text
"commands_tagged": [ ... ]
```
* Users can execute any plugin-determined user command
* Admins can only block users from executing tagged commands

## Default with Conservative Tagging

```text
"commands.tags.escalate": true,
"commands_tagged": [ ... ]
```
* Users can execute any plugin-determined user command, except if also listed in `commands_tagged`
* Tagged users can execute matching commands from `commands_tagged`
* Admins must explicitly assign tags to users to execute commands in `commands_tagged`

## Very Permissive with Flexible Tagging

```text
"commands_user": true,
"commands_tagged": [ ... ]
```
* Users can run ALL commands
* Admins can only block users from executing tagged commands

## Very Permissive with Conservative Tagging

```text
"commands_user": true,
"commands.tags.escalate": true,
"commands_tagged": [ ... ]
```
* Users can run ALL commands, except those listed in `commands_tagged`
* Tagged users can execute matching commands from `commands_tagged`
* Admins must explicitly assign tags to users to execute commands in `commands_tagged`

## Whitelist with Conservative Tagging

```text
"commands_user": [ ... ],
"commands.tags.escalate": true,
"commands_tagged": [ ... ]
```
* Users can execute any command from `commands_user` list, except if also listed in `commands_tagged`
* Tagged users can execute matching commands from `commands_tagged`
* Admins must explicitly assign tags to users to execute commands in `commands_tagged`

## Very Restrictive with Conservative Tagging

```text
"commands_admin": true,
"commands.tags.escalate": true, # or not set
"commands_tagged": [ ... ]
```
* Users cannot execute any command
* Tagged users can execute matching commands from `commands_tagged`
* Note: Setting "commands.tags.escalate" won't matter, as all commands are already admin-only

---

**Note: Following section is older documentation, preserved for reference - out of date**

---

# Default Behaviour

* Plugins register commands as either admin-level or user-level commands
* User-level commands can be elevated to admin-level via:
  * `config.commands_admin`
  * `config.conv.convid.commands_admin` (highest priority)

# "Whitelist" Mode

* Can be triggered on a per-conversation or global level
* Any command can be downgraded to user-level via:
  * `config.commands_user` - globally overrides Default Behaviour
  * `config.conv.convid.commands_user` (highest priority)
    * any other conversation still runs with Default Behaviour

# Role-based Access (WIP)

Note: This is a work-in-progress - this section contains speculation, hearsay, arguments 
  and current developments and is subject to change ;P

Related Issue: https://github.com/hangoutsbot/hangoutsbot/issues/121

**Expected behaviours**

* Overrides all other behaviours
  * Would be too confusing otherwise to dev and use properly
* Makes use of per-user memory.json to store individual roles
  * Requires modification of some plugins to standardise this behaviour
  * Structure may lead to inefficiencies when searching for [matching roles in a userlist] 
    (https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/plugins/restrictedadd.py#L81), 
    may require dual usage of original structure and the per-user memory entry.
* Default roles for all users set in config.json 

**In current dev branch:**

* For users, roles can be defined via 
  1. global
     * `"roles" : { "role1": [user_id], " role2": [user_id]}`
* For commands, roles can be assigned via:
  1. global
     * `"command_role1": [cmd1, cmd2]`
  2. per-conversation
     * `"command_role1": [cmd1, cmd2]`