Requires plugin: **convtools**

The Hangups library implements rudimentary functionality for creating conversations and adding users. This
plugin implements a basic set of (admin-only) commands to manage users and chats. It is subject to change.

# Admin Commands

## Adding User(s)

```
/bot addusers 
  <user id> 
  [<user id>]*
  [into <conv id>]
```

* Add specified user(s) into current conversation or specified conversation (with the `into` parameter)

```
/bot addme <conv id>
```

* Add the initiating user into the specified conversation
* Expands internally to `/bot addusers <initiating user id> into <conv id>`

## Creating a Conversation (1-on-1 or Group)

```
/bot createconversation
  <user id> 
  [<user id>]*
  [group]
```

* Create a new conversation with the bot and specified user(s)
* If only one user id specified, will attempt to create a 1-to-1 chat, unless `group` is specified
  * You cannot convert a 1-to-1 conversation into a group chat once created or vice-versa
  * 1-to-1 conversations are unique and can only be created once per user - attempting to recreate it
    will simply reuse the existing 1-to-1
  * You can create as many group conversations with a single user or multiple users, even if the group
    contains the same set of users
* Outputs text to the new conversation to raise the chat window on clients

## Refreshing a Conversation

```
/bot refresh
  [conversation] <conv id>
  [without <user id> [<user id>]*]
  [add <user id> [<user id>]*]
  [quietly]
  [norename]
```

* Creates a new group conversation based on the list of users from the specified conversation
  * Specify a list of user ids to exclude with `without`
  * Specify a list of new user ids to include with `add`
* Outputs: 
  * "group refreshed" to the new conversation - this is required to raise the chat window on clients  
  * "group has been obsoleted" to the "source" conversation - disable this by specifying "quietly"
  * refresh statistics such as the number of users removed/added will be output to the initiating conversation
* The bot will also automatically rename the new conversation with the old conversation title and add `[DEFUNCT]` to the old conversation title - this behaviour can be disabled by specifying either "quietly" or "norename"
* Specify "test" to check the results of your command without the bot actually doing anything
* **`[ver<=2.7.1]`** An authorisation token was required to confirm any action - follow the instructions to copy and paste the token into your command to authorise it.

## Kicking Users

**Availability: Bot Version 2.7.2 and Up**

```
/bot kick
  <optional conversation id, otherwise use current>
  <user id> [<user id>]*
  [quietly]
  [test]
```

* This isn't a true "kick" as Hangouts doesn't implement actual user in-conversation user management functions. Instead it expands internally to `/bot refresh <conversation id> without <user id>`
* If you do not wish to alert the users you are kicking, specify "quietly"
* Specify "test" if you wish to test the command without the bot doing anything