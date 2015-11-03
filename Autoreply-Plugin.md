Requires plugin: **autoreply**

# Basic Configuration

Manual configuration example for `config.json`:
```
  "autoreplies_enabled": true,
  "autoreplies": [
    [
      [
        "hi bot",
        "hello bot"
      ],
      [
        "hi there",
        "hello there",
        "heya"
      ]
    ],
    [
      [
        "regex:ooo+h"
      ],
      "AH!"
    ],
    [
      [
        "\u8fb2\u66c6\u65b0\u5e74",
        "\u519c\u5386\u65b0\u5e74"
      ],
      "Happy Chinese New Year!"
    ]
  ],
```

The above configuration activates autoreplies globally (`"autoreplies_enabled": true`) and 
  sets up three automated responses:
* "hi bot" and "hello bot" triggers "hi there", "hello there" or "heya" **randomly**
* "oooh" and variations of the text with more "o"s (e.g. "ooooooh") triggers "AH!"
* "農曆新年" and "农历新年" triggers "Happy Chinese New Year!"

You can also activate autoreplies on a per-conversation basis by specifying the above keys
  inside a specific `conversations` block:
```
"conversations": {
  "<convid>": {
    "autoreplies_enabled": true,
    "autoreplies": [ ... ]
  }
}
```

# Admin commands:

`/bot autoreply`
* Bot will list all autoreplies in the system

`/bot autoreply add [["question"], "answer"]`
* Bot will add an autoreply, when somebody says 'question' the bot will respond 'answer'.

`/bot autoreply remove [["question"], "answer"]`
* Bot will remove an autoreply

# Tag Support

The plugin supports the following **per-user** tags:
* `autoreplies-enable` (higher priority than `config.json`)
* `autoreplies-disable` (highest priority)

Therefore, you can disable autoreplies globally with `config["autoreplies_enabled"]` or [per-conversation]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Configuration#conversations), and still enable
  individual users with the `enable-autoreplies` tag, or enable autoreplies globally/per-conversation, and
  disable it on per-user basis with the `disable-autoreplies` tag.

# Advanced Features

Availability: **Bot Version 2.7.2 and up**

Sample configuration:
```
"autoreplies": [
  [
    [
      "tell me something private"
    ],
    "ONE_TO_ONE:Text <em><pre>{event.text}</pre></em> trigger by <b>{event.user.full_name}</b> in <b>{conv_title}</b>"
  ],
  [
    "JOIN",
    "HOST_ONE_TO_ONE:You added {participants_namelist} into <b>{conv_title}</b>"
  ],
  [
    "JOIN",
    "GUEST_ONE_TO_ONE:You joined <b>{conv_title}</b>. Please behave yourself, {guest.full_name}!"
  ],
  [
    "LEAVE",
    "GUEST_ONE_TO_ONE:Sorry to see ya go, {guest.full_name}!"
  ]
]
```

## 1-to-1 Messaging

Prefixing a message with `ONE_TO_ONE:` will send any auto-reply to the initiating user's 1-to-1, subject to availability. If the user has `/bot optout`, no message will be sent and an error will be logged. If this prefix is not set (as per simple configuration), the message will be sent to the conversation where the event occurred, as usual.

## Responding to JOIN and LEAVE events

Setting the "`JOIN`" or "`LEAVE`" string instead of a `[keyword list]` will trigger an auto-reply when the appropriate membership change occurs.
  * For obvious reasons, it is recommended to used these kind of auto-replies only as a [**per-conversation setting**](Configuration#conversations)
  * When a `JOIN` occurs, the initiating user (the "host" who invited the users) can be privately messaged via the `ONE_TO_ONE:` or `HOST_ONE_TO_ONE:` message prefix; each of the invitees (the "guest" users who were added) can be messaged privately with the `GUEST_ONE_TO_ONE:` message prefix
  * When a `LEAVE` occurs, the leaving user can be messaged privately with the `GUEST_ONE_TO_ONE:` message prefix

## Personalising Auto-reply Messages

The message string supports [python format specification](https://docs.python.org/3/library/string.html#formatspec) and can can perform substitution for specific tokens to personalise the sent message:
  * `{event}` contains all data in the Event object
    * `{event.user.full_name}` contains the full name of initiating user 
  * `{conv_title}` contains a guaranteed title for the conversation
  * `{participants}` contain a list of all Hangups Users that were in a `JOIN` or `LEAVE` event (excluding the initiating user in a `JOIN` event - use `{event.user.full_name}` for this)
  * `{participants_namelist}` contains a human-friendly comma-separated string of all the users in a `JOIN` or `LEAVE` event (excluding the initiating user in a `JOIN` event)
  * `{guest}` is set when the message is prefixed with `GUEST_ONE_TO_ONE` and contains the single Hangups User that is the intended recipient of the private message
    * `{guest.full_name}` contains the full name of the joining/leaving user