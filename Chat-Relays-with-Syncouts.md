Requires plugin: **syncrooms**

Chats can be synced together, called a *syncout*. If a person says something in chat A, 
that message will be relayed into chat B by the bot, and vice-versa, allowing multiple 
rooms to have conversations with each other. The primary use for this is to have more 
than 150 (the current hangout limit) users talking to each other in the same room.

# Basic Configuration

Requires plugin: **syncrooms**

This feature only has two `config.json` keys, documented in the following section:

`syncing_enabled`
* default: `not set`
* If `true`, will look for `config.sync_rooms` and start relaying chats across configured rooms
* Can only be enabled/disabled globally

```
"sync_rooms": [
  [
      "CONVERSATION_1_ID",
      "CONVERSATION_2_ID"
  ],
  [
      "CONVERSATION_3_ID",
      "CONVERSATION_4_ID",
      "CONVERSATION_5_ID"
  ]
]
```
* a list containing another set of lists, which contains conversation IDs to sync, this allows
  the bot to support multiple separately-synced chats e.g. rooms A, B, C and D, E separately.

## Special note for legacy syncouts configuration

Older bots would be configured using the legacy syncout configuration. The plugin will 
**automatically migrate** these old configurations to the new format by rewriting your
`config.json` file. Other keys in `config.conversations` will not be affected by the 
migration to preserve compatibility with older features.

The legacy configuration is provided here for reference purposes - it may be removed in
the future:
```
"conversations":
{
  "CONVERSATION_1_ID": {  
    "sync_rooms": ["CONVERSATION_1_ID", "CONVERSATION_2_ID"]  
  },  
  "CONVERSATION_2_ID": {  
    "sync_rooms": ["CONVERSATION_1_ID", "CONVERSATION_2_ID"]
  },  
  "CONVERSATION_3_ID": {  
    "sync_rooms": ["CONVERSATION_3_ID", "CONVERSATION_4_ID", "CONVERSATION_5_ID"]  
  },
  "CONVERSATION_4_ID": {  
    "sync_rooms": ["CONVERSATION_3_ID", "CONVERSATION_4_ID", "CONVERSATION_5_ID"]  
  },
  "CONVERSATION_5_ID": {  
    "sync_rooms": ["CONVERSATION_3_ID", "CONVERSATION_4_ID", "CONVERSATION_5_ID"]  
  }
}
```

# Managing Syncouts via Bot Commands

Requires plugin: **syncrooms**, **syncrooms_config**

The **syncrooms_config** plugin implements two powerful bot commands to manage syncrooms directly from
Hangouts without messing around with `config.json`.

`/bot attachsyncout <conversation id> [<conversation id>] ...`
* supplying one conversation id that isn't the current conversation id will make the bot attempt to 
  either attach to an existing syncout that already contains the supplied conversation id; OR create a 
  new syncout with the current and supplied conversation.
* supplying a list of conversation ids will make the bot attempt to either attach to an existing syncout
  as long as one of the supplied conversation id matches an existing one in the existing syncout; OR create
  a new syncout with all the conversation ids supplied.

`/bot detachsyncout [<conversation id>]`
* WARNING: calling this without parameters will will make the bot attempt to detach the current conversation 
  from a syncout.
* calling this with a conversation id will make the bot attempt to detach the specified conversation from
  a syncout.