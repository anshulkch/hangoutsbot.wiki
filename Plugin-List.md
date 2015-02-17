* [**default**](https://github.com/nylonee/hangupsbot/wiki/Default-Commands-Plugin):
  standard set of commands that can be used for bot administration and testing
* **urbandict**: get definitions from the creative users at http://www.urbandictionary.com
* [**syncrooms**](https://github.com/nylonee/hangupsbot/wiki/Syncouts-Plugin): relay messages
  between different conversation groups
  * [**syncrooms_config**]
      (https://github.com/nylonee/hangupsbot/wiki/Syncouts-Plugin#managing-syncouts-via-bot-commands): 
    attach/detach conversation to syncouts using bot commands
  * [**syncrooms_autotranslate**]
      (https://github.com/nylonee/hangupsbot/wiki/Syncouts-Plugin#automatic-translation-in-syncout-rooms): 
    automatic translation of chats between conversation groups
* [**subscribe**](https://github.com/nylonee/hangupsbot/wiki/Subscribe-Plugin):
  receive alerts when specific keywords are said in a chat
* **simplytranslate**: translate any sentence with Google Translate integration
* **restrictedadd**: only authorised users can add the bot into a conversation
* [**namelock**](https://github.com/nylonee/hangupsbot/wiki/Namelock-Plugin):
  lock the title of any group conversation and prevent users from changing it
* [**mentions**](https://github.com/nylonee/hangupsbot/wiki/Mentions-Plugin):
  receive an alert when somebody @mentions your name or nickname
* [**lottery**](https://github.com/nylonee/hangupsbot/wiki/Lottery-Plugin):
  administrators can create and run "lucky draws" for users
* [**lookup**](https://github.com/nylonee/hangupsbot/wiki/Lookup-Plugin):
  search a linked google spreadsheet and return the row
* **example_watchmembers**: example plugin that watches users joining and leaving
* **example_printrenames**: example plugin that watches conversation renames
* **example_memory**: example plugin that demonstrates bot user and conversation memory
* [**easteregg**](https://github.com/nylonee/hangupsbot/wiki/Hangouts-Easter-Eggs-Plugin):
  delight (annoy) users with ponies and pitchforks!
* [**chance**](https://github.com/nylonee/hangupsbot/wiki/Chance-Plugin):
  users can roll a dice and flip coins
* **autoreply**:
  xmikos original auto-reply code, now as a plugin
* **_legacy_forwarding**:
  xmikos original forwarding code, now as a plugin

developer's note: actual plugin files are matched to their names above, thus the source file for the **default** plugin is named default**.py** in the `plugins/` folder