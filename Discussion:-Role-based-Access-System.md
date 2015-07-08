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

# Role-based Access

(still working on this section)

## Role Definition (highest to lowest priority)

1. per-conversation config | config.conv.convid.roles.role => [userid]
2. user memory             | memory.user.userid.roles => [role]
3. global                  | config.role.default => [role]

## Roles

* admin (built-in)
* user (built-in)
* botkeeper
* mod
* comm

## Command Assignment

* admin (built-in)
* user (built-in)
