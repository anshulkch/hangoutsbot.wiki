Requires plugin: **convtools**

The Hangups library implements rudimentary functionality for creating conversations and adding users. This
plugin implements a basic set of (admin-only) commands to manage users and chats. It is subject to change.

# Admin Commands

## Adding User(s)

```
/bot addusers 
  <user id> 
  [<user id>]*
  [into <chat id>]
```

* Add specified user(s) into current conversation or specified conversation (with the `into` parameter)

```
/bot addme <chat id>
```

* Add the initiating user into the specified conversation
* Expands internally to `/bot addusers <initiating user id> into <chat id>`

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
  conversation <chat id>
  [without <user id> [<user id>]*]
  [add <user id> [<user id>]*]
  [AUTHORIZATION KEY]
```

* Creates a new group conversation based on the list of users from the specified chat
  * Specify a list of user ids to exclude with `without` (pseudo-kick)
  * Specify a list of new user ids to include with `add`
* Outputs text ("group refreshed") to the resulting new conversation - this is required to raise
  the chat window on clients
* Outputs text ("group obsoleted") to the "source" conversation - 
  there is a minor bug with this presently that issues the message to the conversation where the command 
  is run (which is usually the private 1-on-1 conversation)
* **IMPORTANT:** The disruptive nature of this command requires additional confirmation from the 
  initiating user:
  1. When first called, the bot will message a one-use AUTHORIZATION KEY to the initiating user's
     1-on-1 chat with further instructions
  2. The same command must be repeated with the AUTHORIZATION KEY appended to the command to
     execute the actual refresh