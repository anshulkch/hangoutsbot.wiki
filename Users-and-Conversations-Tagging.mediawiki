Tagging allows arbitrary string tokens, otherwise known as "tags", to be attached to users and conversations.

Tags are used to...

* [[Tags-List|Enable/disable special plugin behaviours]]
* '''<code>[ver>=2.7]</code>''' Provide [[Access-Control-with-Tags|fine-grained access controls to plugins and loaded commands]]
* '''<code>[ver>=2.7]</code>''' [[Permanent-Memory#retrieving-and-filtering-the-conversations-catalog|Retrieve list of conversations with matching tags]]

== Tag Scopes ==

The tagging backend supports 3 scopes of tagging:

* '''per-conversation''' tagging: tag any conversation
* '''per-user''' tagging: tag any user
* '''''per-conversation-user-override''''' tags: tag any user for a specific conversation - the tags only applies to  the user in that specific conversation, otherwise global per-user tags will be used
* '''Important:''' Tags assigned via per-conversation-user-override will supersede any per-user tags that the user might have globally, when inside the specified conversation.

== Basic Tag Manipulation ==

'''<code>[ver<2.7]</code>''' Requires plugin: '''unittest_tags''', '''<code>[ver>=2.7]</code>''' no plugin dependency

This section lists common tasks that can be performed with tag-related <code>/bot</code> commands.

=== add single tag ===

<code>tagset <"conv"|"user"|"convuser"> <id> <tag></code>

* Adds <tag> to specified <code>conv</code>ersation or <code>user</code> <code><id></code>
* If <code>convuser</code> is specified, then <code><id></code> must be of format: <code><conv id>|<user id></code> - this creates a  '''per-conversation-user-override''' - the tag will only apply to the user when the user is in the  specified conversation
* <code>convuser</code> tags always override any global user tags
* '''<code>[ver>=2.7]</code>''' <code><conv id></code> supports wildcard types <code>GROUP</code> and <code>ONE_TO_ONE</code>, which matches any group chat or the user's one-to-one conversation with the bot, respectively. Additionally the <code>*</code> wildcard is supported in <code><user id></code>, which matches any user in the given conversation. These wildcards can be combined with each other e.g. <code>ONE_TO_ONE:*</code> matches all users in their one-to-one conversations.
* '''<code>[ver>=2.7]</code>''' Allowed characters in <code><tag></code>: letters, numbers, underscore <code>_</code>, dash <code>-</code> and the [https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#commandstagsdeny-prefix deny prefix] (default: <code>!</code>)
* Usage examples:

```text
/bot tagset user 100000000000000000000 user-tag
/bot tagset conv AAAAAAAAAAAAAAAAAAAAAAAAAA conv-tag
/bot tagset
    convuser
    AAAAAAAAAAAAAAAAAAAAAAAAAA|100000000000000000000
    user-tag-in-conv
```

=== remove single tag ===

<code>tagdel <"conv"|"user"|"convuser"> <id> <tag></code>

* Removes <tag> from specified <code>conv</code>ersation or <code>user</code> <code><id></code>
* If <code>convuser</code> is specified, then <code><id></code> must be of format: <code><conv id>|<chat id></code> - this removes a  '''per-conversation-user-override'''
* Usage examples:

```text
/bot tagdel user 100000000000000000000 user-tag
/bot tagdel conv AAAAAAAAAAAAAAAAAAAAAAAAAA conv-tag
/bot tagdel
    convuser
    AAAAAAAAAAAAAAAAAAAAAAAAAA|100000000000000000000
    user-tag-in-conv
```

=== batch tags removal ===

<code>tagspurge <"user"|"conv"|"convuser"|"tag"|"usertag"|"convtag"> <id|"ALL"></code>

* Purge bot memory of specified object type identified by <code><id></code>, or everything if <code>ALL</code> specified -  '''HANDLE WITH CARE!'''
* Types:
** <code>user</code> will purge both global per-user tags '''and''' per-conversation-user-overrides
** <code>conv</code> will '''not''' purge per-conversation-user-overrides
** <code>tag</code> will purge matching tags in users, conversations and per-conversation-user-overrides - use <code>usertag</code> and <code>convtag</code> if you only intend to purge one or the other
** <code>ALL</code> must be specified in ALL-CAPS and will clear all objects of the specified type

=== view applicable command tags ===

'''<code>[ver>=2.7]</code>'''

<code>tagscommand <command name></code>

* Outputs all applicable tags for specified <code><command name></code>, also indicates the tag definition source (i.e. from plugin, global or per-conversation configuration)
* More complete than <code>/bot plugininfo</code> from [[Core-Commands#basic-commands|Basic Commands]], as this command also detects and list tag definitions registered via [[Configuration#commands_tagged|<code>commands_tagged</code>]]
* Useful for bot administrators who need to assign [[Access-Control-with-Tags|command access rights to users]]

=== view active user tags ===

<code>tagsuser <user id> [<conv id>]</code>

* Outputs all applicable tags for <code><user id></code> for specified <code><conv id></code> or globally - the extra  context of <code><conv id></code> is important, as a user may have an active '''per-conversation-user-override''',  which can override global tags

=== user list with active tags ===

<code>tagsuserlist <conv id> [<tag> [<tag>] ...]</code>

* Returns a list of all user ids and any active tags for <code><conv id></code>, filtered by <code><tag></code> if supplied -  if multiple <code><tag></code> parameters are supplied, then the user must have all matching <code><tag></code> items.

=== view raw tags ===

<code>tagindexdump</code>

* Dumps the state of <code>bot.tags.indices</code>, mainly for debugging

== Framework Documentation ==

The framework exposes the <code>bot.tags</code> object for use by plugins.

=== <code>bot.tags</code> ===

All tagging functions are available from the <code>bot.tags</code> object.

==== add a tag ====

<code>bot.tags.add("<type>", "<id>", "<tag>"</code>

* <code><type></code> can be string <code>"user"</code>, <code>"conv"</code>, or <code>"convuser"</code>:
** <code>user</code> adds a '''global per-user''' <code><tag></code>
** <code>conv</code> adds a '''global per-conversation''' <code><tag></code>
** <code>convuser</code> adds a '''per-conversation-user-override''' <code><tag></code>
*** <code><id></code> must be format <code>convid|userid</code> e.g. <code>XYZ|123</code>
*** '''<code>[ver>=2.7]</code>''' <code><conv id></code> supports wildcard types <code>GROUP</code> and <code>ONE_TO_ONE</code>, which matches any  group chat or the user's one-to-one conversation with the bot, respectively. Additionally the <code>*</code>  wildcard is supported in <code><user id></code>, which matches any user in the given conversation.  These wildcards can be combined with each other e.g. <code>ONE_TO_ONE:*</code> matches all users in their  one-to-one conversations.
* returns <code>True</code> on successful removal, <code>False</code> if nothing is written to storage
* exception handling:
** raises <code>TypeError</code> if unrecognised tag type (not <code>user</code>, <code>conv</code> or <code>convuser</code>)
** raises <code>ValueError</code> if <code>convid</code>, <code>userid</code> does not exist
* used in <code>/bot tagset ...</code>

==== remove a tag ====

<code>bot.tags.remove("<type>", "<id>", "<tag>")</code>

* <code><type></code> can be string <code>"user"</code>, <code>"conv"</code>, or <code>"convuser"</code>:
** <code>user</code> removes a '''global per-user''' <code><tag></code>
** <code>conv</code> removes a '''global per-conversation''' <code><tag></code>
** <code>convuser</code> removes a '''per-conversation-user-override''' <code><tag></code>
*** <code><id></code> must be format <code>convid|userid</code> e.g. <code>XYZ|123</code>
* <code><id></code> and <code><tag></code> must match an existing entry type to remove
* returns <code>True</code> on successful removal, <code>False</code> if nothing is written to storage
* exception handling:
** raises <code>TypeError</code> if unrecognised tag type (not <code>user</code>, <code>conv</code> or <code>convuser</code>)
** raises <code>ValueError</code> if <code>convid</code>, <code>userid</code> does not exist
* used in <code>/bot tagdel ...</code>

==== batch remove various tag types ====

<code>bot.tags.purge(<type>, <id|"ALL">)</code>

* <code>type</code> can be string <code>"user"</code>, <code>"conv"</code>, <code>"convuser"</code>, <code>"tag"</code>, <code>"usertag"</code>, or <code>"convtag"</code>:
** <code>user</code> will purge both global per-user tags '''and''' per-conversation-user-overrides
** <code>conv</code> will '''not''' purge per-conversation-user-overrides
** <code>tag</code> will purge matching tags in users, conversations and per-conversation-user-overrides - use <code>usertag</code>  and <code>convtag</code> if you only intend to purge one or the other
* <code>ALL</code> must be specified in ALL-CAPS and will clear all objects of the specified <code><type></code>
* exception handling:
** raises <code>TypeError</code> if unrecognised tag type (not <code>user</code>, <code>conv</code> or <code>convuser</code>)
** raises <code>ValueError</code> if a <code>convid</code>, <code>userid</code> does not exist
* used in <code>/bot tagspurge ...</code>

==== retrieve active tags for user and conversation ====

<code>bot.tags.useractive("<user id>", ["<conv id>"])</code>

* return list of active tags for specified <code><user id></code>, or empty list
* supplying <code><conv id></code> takes advantage of any '''per-conversation-user-override''' set  for the <code><user id></code> and <code><conv id></code> and is '''highly-recommended'''
* if no <code><conv id></code> is supplied, only the user's global tags (if any) will be returned
* used in <code>/bot tagsuser ...</code>

==== retrieve users list with tags (with filter) ====

<code>bot.tags.userlist("<conv id>", [[tags]])</code>

* returns <code>{dictionary}</code> of participating users to tag list (<code><chat id></code> to <code>[tags]</code>), or empty dict
* supply optional list of tags to filter the list - if tag list supplied, user must have all specified tags
* used in <code>/bot tagsuserlist ...</code>

=== <code>bot.tags.indices</code> ===

The bot stores an in-memory index of tags-to-objects and objects-to-tags.
This enables fast lookups instead of having to iterate through large list of users and conversations when seeking a tag or vice-versa. 
The in-memory index has the following keys:

* <code>bot.tags.indices["user-tags"]</code>
* <code>bot.tags.indices["tag-users"]</code>
* <code>bot.tags.indices["conv-tags"]</code>
* <code>bot.tags.indices["tag-convs"]</code>

<p class="githubfix">
'''These keys should not be modified directly.''' 
</p>

Instead, they are manipulated via internal functions <code>bot.tags.add_to_index()</code> and <code>bot.tags.remove_from_index()</code>.
In most cases plugin developers will not have to directly manipulate or access the index.
This index is refreshed from <code>memory.json</code> on every bot restart and is kept up-to-date automatically by the tagging backend.

== Plugin Source Examples ==

To help plugin developers implement tagging support into their code while maintaining support for legacy/original management commands and configuration methods, here are some links with a short description on what was was done:

* <code>bot.tags.userlist</code> used to retrieve list of users with a specific tag: 
** https://github.com/hangoutsbot/hangoutsbot/blob/10bcfbbe06ab116c23ea4f749f018d05c36b5821/hangupsbot/plugins/monitoradds.py#L37
** https://github.com/hangoutsbot/hangoutsbot/blob/10bcfbbe06ab116c23ea4f749f018d05c36b5821/hangupsbot/plugins/restrictedadd.py#L29
* <code>bot.tags.useractive</code> used to check whether a specific user in a conversation has a specific tag:
** https://github.com/hangoutsbot/hangoutsbot/blob/10bcfbbe06ab116c23ea4f749f018d05c36b5821/hangupsbot/plugins/autoreply.py#L16
