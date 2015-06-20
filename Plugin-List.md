* **_example_shutup**: example plugin that demonstrates sending handler priority and 
  suppression. **WARNING: enabling this blocks all bot messages!**
* **_legacy_forwarding**:
  xmikos original forwarding code, now as a plugin
* [**api**](https://github.com/nylonee/hangupsbot/wiki/API-Plugin):
  API to allow external services to run commands on the bot.
* [**autoreply**](https://github.com/nylonee/hangupsbot/wiki/Autoreply-Plugin):
  bot will automatically reply to some keyword it sees in chats
* **botaliases**: Allows for the bot to take in customized aliases (beyond `/bot`)
* [**chance**](https://github.com/nylonee/hangupsbot/wiki/Chance-Plugin):
  users can roll a dice and flip coins
* [**cleverbot**](https://github.com/nylonee/hangupsbot/wiki/Cleverbot-Plugin):
  implements (unofficially) [Cleverbot](http://www.cleverbot.com/) replies to user messages
* [**convtools**]
    (https://github.com/nylonee/hangupsbot/wiki/Conversation-Tools-Plugin): 
  add users and create conversations
* [**convtools_invitations**](https://github.com/nylonee/hangupsbot/wiki/Conversation-Invitations-Plugin): Invite users to chats
* [**default**](https://github.com/nylonee/hangupsbot/wiki/Default-Commands-Plugin):
  standard set of commands that can be used for bot administration and testing
* [**dnd**](https://github.com/nylonee/hangupsbot/wiki/DND-Plugin): 
  sets *Do Not Disturb* status, used by plugins: **mentions**, **subscribe**
* [**easteregg**](https://github.com/nylonee/hangupsbot/wiki/Hangouts-Easter-Eggs-Plugin):
  delight (annoy) users with ponies and pitchforks!
* **example_memory**: example plugin that demonstrates bot user and conversation memory
* **example_printrenames**: example plugin that watches conversation renames
* **example_watchmembers**: example plugin that watches users joining and leaving
* [**image_linker_reddit**](https://github.com/nylonee/hangupsbot/wiki/Image-Linker:-Reddit-Plugin):
  detects keywords and displays meme-related images (based on [Reddit Image Linker Bot]
    (http://www.reddit.com/r/image_linker_bot/comments/2znbrg/image_suggestion_thread_20/)) 
* **image_links**: detects user-posted image links and attaches the image 
  (works with [imgur](https://imgur.com) links too!)
* [**image_memegenerator**](https://github.com/nylonee/hangupsbot/wiki/Image-Linker:-Meme-Generator-Plugin): 
  searches and returns related meme from http://memegenerator.net/
* [**image_screenshot**](https://github.com/nylonee/hangupsbot/wiki/Image-Screenshot-Plugin): 
  take screenshots of urls (with the [phantomjs](http://phantomjs.org/) headless web-browser)
* [**lookup**](https://github.com/nylonee/hangupsbot/wiki/Lookup-Plugin):
  search a linked google spreadsheet and return the row
* [**lottery**](https://github.com/nylonee/hangupsbot/wiki/Lottery-Plugin):
  administrators can create and run "lucky draws" for users
* [**mentions**](https://github.com/nylonee/hangupsbot/wiki/Mentions-Plugin):
  receive an alert when somebody @mentions your name or nickname
* [**monitoradds**](https://github.com/nylonee/hangupsbot/wiki/Monitoradds-Plugin):
  warn non-admin/*mod* users who add others into group hangouts 
* [**namelock**](https://github.com/nylonee/hangupsbot/wiki/Namelock-Plugin):
  lock the title of any group conversation and prevent users from changing it
* [**restrictedadd**](https://github.com/nylonee/hangupsbot/wiki/Restricted-Add-Plugin): 
  only authorised users can add the bot into a conversation
* **simplewikipedia**: retrieve info from wikipedia with `/bot wiki <term>`
* [**simplytranslate**](https://github.com/nylonee/hangupsbot/wiki/Simply-Translate-Plugin): 
  translate any sentence with Google Translate integration
* [**slack**](https://github.com/nylonee/hangupsbot/wiki/Slack-Plugin): Sync hangouts messages with slack messages (including Syncouts)
* **starter**: basic set of tools and functionality to get the bot running
* [**subscribe**](https://github.com/nylonee/hangupsbot/wiki/Subscribe-Plugin):
  receive alerts when specific keywords are said in a chat
* [**syncrooms**](https://github.com/nylonee/hangupsbot/wiki/Syncouts-Plugin): relay messages
  between different conversation groups
  * [**syncrooms_config**]
      (https://github.com/nylonee/hangupsbot/wiki/Syncouts-Plugin#managing-syncouts-via-bot-commands): 
    attach/detach conversation to syncouts using bot commands
  * [**syncrooms_autotranslate**]
      (https://github.com/nylonee/hangupsbot/wiki/Syncouts-Plugin#automatic-translation-in-syncout-rooms): 
    automatic translation of chats between conversation groups
* **urbandict**: get definitions from the creative users at http://www.urbandictionary.com 
  with `/bot urbandict <term>`
* **wolframalpha**: Query [WolframAlpha](http://www.wolframalpha.com/) using `/bot ask <term>`. Be sure to grab an API key from the [website](http://products.wolframalpha.com/api/)

developer's note: actual plugin files are matched to their names above, thus the source file for the **default** plugin is named default**.py** in the `plugins/` folder