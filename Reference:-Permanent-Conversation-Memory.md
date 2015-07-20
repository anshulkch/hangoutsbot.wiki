# Data structure

The bot stores a persistent memory of all conversations in `memory.json`, also known as **convmem**. 
  The memory of each conversation is updated each time the bot is run and for every event 
  that occurs during the bot's operation. The structure of the "convmem" is directly accessible 
  via `bot.conversations.catalog`, and is as follows:
```
bot.conversations.catalog = {
  '<conversation id>' : {
    "source": "init", // or event
    "title": "<conversation title>",
    "type": "GROUP", // or ONE_TO_ONE
    "updated": "20150101000000",
    "users": [
      [
        [ "<user chat id>", "<user gaia id>" ],
        "<user full name>"
      ],
      [
        [ "<user chat id>", "<user gaia id>" ],
        "<user full name>"
      ],
      [ ... ]
    ]
  },
  '<conversation id>' : { ... }
}
```

# Helper Functions

## retrieving and filtering the conversations catalog

`bot.conversations.get([<convfilter>])`

* returns a filtered conversation catalog based on `<convfilter>`
* `<convfilter>` can be a conversation id - will return single matching conversation as a dict
  * examples: 
    * `[(convid, convdata)] = bot.conversations.get(<conversation id>).items()`
    * `[convdata] = bot.conversations.get(<conversation id>).values()`
* calling without `<convfilter>` will return the same output as `bot.conversations.catalog`

## conversation titles

`bot.conversations.get_name(<conversation object|conversation id>)`

* drop-in replacement for `hangups.ui.utils.get_conv_name`
* returns the conversation name for the given conversation object or id

## list unique users from one or more conversations

`bot.get_users_in_conversation(<conversation id|[list of conversation ids]>)` 

* returns a list of unique [hangups.user.User]
    (https://github.com/tdryer/hangups/blob/153a13d1766cf90eea0a2b4a9f8638c70ec3e595/hangups/user.py#L15) 
  for the given conversation id(s)
* the user list is derived from two sources:
  * `bot.conversations.catalog`
    * always complete
    * basic fields only: `id_.chat_id`, `id_.gaia_id`, `full_name`, `is_self`
  * `bot._user_list._user_dict`
    * if available, overwrites the incomplete entry derived from `bot.conversations.catalog`
    * incomplete for less active users
    * additional fields: `emails`, `photo url`, `first_name`
* each user object in the list will **always** have the following values set properly:
```
user
  .id_
    .chat_id
    .gaia_id
  .full_name
  .is_self
```
* never returns the bot's own user details, please see [`bot.user_self()`]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/%60bot%60-functions-for-developers)

## retrieve most-complete single user record

`bot.get_hangups_user(<string chat_id|namedtuple hangups.user.UserID>, [<conv id>])`

* workaround for unreliable hangups user list (related to forgotten conversation bug)
* returns a single [hangups.user.User]
    (https://github.com/tdryer/hangups/blob/153a13d1766cf90eea0a2b4a9f8638c70ec3e595/hangups/user.py#L15) 
  for the supplied parameter(s)
* tries hangups-based `bot._user_list` first and will re-construct the `hangups.user.User` 
  object from permanent conversation memory if not found. if the user still cannot be found,
  will return a user with name "unknown user"
* reconstructing from permanent conversation memory is inefficient, and can be made 
  faster by supplying optional `<conv id>` to find the user record, otherwise the helper
  will search all conversations for the first occurrence of the user `chat_id`
* the user object will **always** have the following values set properly:
```
user
  .id_
    .chat_id
    .gaia_id
  .full_name
  .is_self
```
* depending on the source the user object may also have the following fields set correctly: 
  `emails`, `photo url`, `first_name`