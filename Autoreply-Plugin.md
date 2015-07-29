Requires plugin: **autoreply**

# Configuration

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

`/bot autoreply add [['question'], 'answer']`
* Bot will add an autoreply, when somebody says 'question' the bot will respond 'answer'.

`/bot autoreply remove [['question'], 'answer']`
* Bot will remove an autoreply

# Tag Support

The plugin supports the following **per-user** tags:
* `enable-autoreplies` (higher priority than `config.json`)
* `disable-autoreplies` (highest priority)

Therefore, you can disable autoreplies globally with `config["autoreplies_enabled"]` or [per-conversation]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Configuration#conversations), and still enable
  individual users with the `enable-autoreplies` tag, or enable autoreplies globally/per-conversation, and
  disable it on per-user basis with the `disable-autoreplies` tag.