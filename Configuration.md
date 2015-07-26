# config.json

This page will list everything you can add to your config.json (probably stored in ~/.local/share/hangupsbot on linux) and what all of them do, as well as an explanation of the default config.json

## Default

Minimum configuration to get the bot working 

### `admins`

``` 
"admins": []
```

This key defines bot administrators and is an empty list for new bots. During [Initial Configuration]
  (https://github.com/hangoutsbot/hangoutsbot/blob/master/INSTALL.md#initial-configuration), the starter
  plugin will add the first administrator "chat id" to this list automatically.

It can also be configured manually, by editing the file and adding chat ids to the list. Example:
```
"admins": [
  "111111111111111111111",
  "111111111111111111112",
  "111111111111111111113"
]

# Note: Chat ids are always numerical, and identify the Hangouts user
```

Note: A bot can have unlimited administrators.

### `plugins`

```
"plugins": []
```

This key defines which plugins to load at bot startup as well as the order of plugin loading. 
  Leaving this unset or a blank list will load all available plugins (and sub-plugins) with arbitrary 
  startup order (based on filesystem).

Developer Note: Plugin names always correspond to their actual file (or folder names) on the filesystem.
  Therefore, `example_plugin` will load `plugins/example_plugins.py` or `plugins/example_plugins/__init__.py`

#### plugins in sub-folders

Some complex plugins may be stored inside a sub-folder inside the plugins directory. 
  The base plugin usually can be loaded by specifying the folder name in the `plugins` key:
```
"plugins": ["example"] 

# loads the base plugin inside plugins/example/ 
```

Occasionally, a plugin may contain additional related sub-plugins inside the sub-folder 
  and the structure may resemble the following:
```
+ plugins
  + example
    * __init__.py
    * example_subplugin1.py
    * example_subplugin2.py

# Note: Sub-plugins are always prefixed with the folder/plugin name 
```

To activate the main plugin and its corresponding sub-plugins manually, 
  use the following configuration:
```
"plugins": [
  "example", 
  "example.example_subplugin1", 
  "example.example_subplugin2"
]

# RECOMMENDATION: ALWAYS load the main plugin first before the sub-plugins
```

Note: The bot will automatically load all available sub-plugins if the `plugins` key is 
  unset or a blank list.

### `autoreplies_enabled`, `autoreplies`

```
"autoreplies_enabled": true,
"autoreplies": [
  [
    [
      "hi bot",
      "hello bot"
    ],
    "Hello world!"
  ]
],
```

The default configuration for the [**autoreply plugin**]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Autoreply-Plugin) 
  will allow the bot to reply any message with containing the phrase 
  "hi bot" and "hello bot" with "Hello world!"

For more information, please see the documentation on the [**autoreply plugin**]
  (https://github.com/hangoutsbot/hangoutsbot/wiki/Autoreply-Plugin).

# Others

All other things that can be added to the bots configuration, this can be configurations for plugins, or configuration points that may open other functionality for the bot

### ... 