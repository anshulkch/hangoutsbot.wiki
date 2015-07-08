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
    may require an alternate root memory storage or some kind of in-memory cache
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
