This section details getting started with access control with the new [User & Conversation Tagging](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging) feature officially introduced in bot version 2.7 and above.

[Basic tagging commands](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#basic-tag-manipulation) are also outlined in the aforementioned article 

A read-through of this page is strongly recommended if you are new to the concept of tagging.

Once you are thoroughly familiar with the basics and desire to fully customise the access control system, a proper reference for altering the behaviour of the bot via [`config.json keys`](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#configuration) is available, along with a [step-by-step guide on things you need to consider](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#rolling-your-own-access-control) 

**Plugin Developers:** The article on [Plugin Authoring](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)) has been updated with instructions to add tag support to your plugins via the [Modern Pattern](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)#tags-registration-optional) or [Modern-Alternate Pattern](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)#tags-registration-via-decorator-optional)

# Basic Access Control

Commands and users can be tagged - allowing bot administrators to grant/block access to specific commands.

Bot administrators are not subject to tag-based access control, as they will always bypass any tag checks.

## Default Configuration

With the default bot configuration, commands are automatically assigned preset tags, which can be immediately used to grant user access to admin-level commands or block user access to user-level commands.

> Hint: You can list all tags that are attached to a command with [`/bot tagscommand <command name>`](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#view-applicable-command-tags). `/bot plugininfo` from [Basic Commands](https://github.com/hangoutsbot/hangoutsbot/wiki/Core-Commands#basic-commands) is also capable of listing tagged commands on a per-plugin basis, but does not include tags that might have been registered via [`config["commands_tagged"]`](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#commands_tagged).

With the default configuration, there is still a difference between user and admin commands that are automatically registered by loaded plugins. As before, user commands can be run by any user, and admin commands can only be executed by bot administrators. Now with the default tagging configuration, you can also:

* Block specific users from running specific user commands
* Grant specific users access to specific admin commands

This is made possible because the default configuration automatically registers preset tags for all loaded commands. The preset tags will be of the following pattern: `<plugin name>-<command name>` and `<plugin name>-<command access level>`. Thus, the user-level `ping` command would be auto-tagged as `basic-ping` and `basic-user`; whereas the admin-level `rename` command in the *default* plugin would be auto-tagged: `default-rename` and `default-admin`

> To learn more about modifying the default preset patterns or switching it off entirely, please see [`plugins.tags.auto-register`](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#pluginstagsauto-register)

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

> Command Reference: [Basic Tag Manipulation](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#basic-tag-manipulation)

# Common Access Control Tasks
###### Advanced Access Control

This section outlines several common tasks that bot administrators and/or plugin developers might need to perform.

Note: A full reading of the reference documentation for [User and Conversation Tagging](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging) is recommended.

## reviewing user access and tags

To review tags which are assigned to users, you can use [`/bot tagsuser`](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#view-active-user-tags); [`/bot tagsuserlist`](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#user-list-with-active-tags); and even the impersonate sub-command with [`/bot help impersonate`](https://github.com/hangoutsbot/hangoutsbot/wiki/Core-Commands#getting-help)

## adding tags to commands

You can add extra tags to commands by using the [`commands_tagged`](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#commands_tagged) key in `config.json`

These tags will be combined with the existing preset tags if [`plugins.tags.auto-register`](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#pluginstagsauto-register) is activated.

Plugin developers can also use the new optional `tags` parameter in the [Modern Pattern](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)#tags-registration-optional) or [Modern-Alternate Pattern](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)#tags-registration-via-decorator-optional) to register tags during plugin initialisation.

## reviewing/listing tagged commands

To see which tags are available for commands, you can use [`/bot tagscommand`](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#view-applicable-command-tags); and [`/bot plugininfo`](https://github.com/hangoutsbot/hangoutsbot/wiki/Core-Commands#display-plugin-info) - note that the former has more complete output than the latter, which is more useful for plugin developers

## grant/block per-conversation

You can grant a per-conversation user tag:

``` 
/bot tagset convuser <conv id>|<user id> default-rename
```

To remove a per-conversation user tag:

```text
/bot tagdel convuser <conv id>|<user id> default-rename
```

> Command Reference: [Basic Tag Manipulation](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#basic-tag-manipulation)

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

deny access to tagged commands by prefixing the tag with `!` e.g. `!run-version` - deny has the highest priority. you can change this prefix by specifying it in `config.json` key: [`commands.tags.deny-prefix`](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#commandstagsdeny-prefix). 

> note: you cannot deny commands for admins, as configured admins always bypass this setting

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

> Command Reference: [Basic Tag Manipulation](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#basic-tag-manipulation)

## remove multiple tags at once (purge)

Please see [batch tags removal](https://github.com/hangoutsbot/hangoutsbot/wiki/Reference:-User-and-Conversation-Tagging#batch-tags-removal)

## fully-customised access control

There is a [step-by-step guide on what you need to do](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#rolling-your-own-access-control). Familiarity with the tag system is recommended.

## plugin development

The article on [Plugin Authoring](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)) has been updated to reflect tools that can be used to add tag support to your plugins utilising the [Modern Pattern](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)#tags-registration-optional) or [Modern-Alternate Pattern](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)#tags-registration-via-decorator-optional)