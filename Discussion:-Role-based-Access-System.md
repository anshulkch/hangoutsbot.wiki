# Tag Recipes for Access Levels

Note: Admins can always run all commands

## Permissive

```text
commands_admin: "<anything>", # or not set
commands_user: true,
commands_tagged: [ ... ]
```
* Users can run ALL commands, except if also listed in `commands_tagged`
* Tagged users can run matching commands from `commands_tagged`

## Whitelist

```text
commands_admin: "<anything>", # or not set
commands_user: [ ... ],
commands_tagged: [ ... ]
```
* Users can run any command from `commands_user` list, except if also listed in `commands_tagged`
* Tagged users can run matching commands from `commands_tagged`

## Restrictive

```text
commands_admin: true,
commands_user: <false|null>, # or not set
commands_tagged: [ ... ]
```
* Users cannot run any command
* Tagged users can run matching commands from `commands_tagged`

## Default (with Tagging)

```text
commands_admin: <false|null`>, # or not set
commands_user: <false|null>, # or not set
commands_tagged: [ ... ]
```
* Users can run any plugin-determined user command, except if also listed in `commands_tagged`
* Tagged users can run matching commands from `commands_tagged`

## Default

```text
commands_admin: <false|null`>, # or not set
commands_user: <false|null>,  # or not set
commands_tagged: <false|null`> # or not set

# default
```
* Users can run any plugin-determined user command
* Tagged users have same access as users 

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