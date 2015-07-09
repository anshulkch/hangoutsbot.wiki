* **_example_shutup**: example plugin that demonstrates sending handler priority and 
  suppression. **WARNING: enabling this blocks all bot messages!**
* **_legacy_forwarding**:
  xmikos original forwarding code, now as a plugin
* [**api**](https://github.com/hangoutsbot/hangoutsbot/wiki/API-Plugin):
  API to allow external services to run commands on the bot.
* [**autoreply**](https://github.com/hangoutsbot/hangoutsbot/wiki/Autoreply-Plugin):
  bot will automatically reply to some keyword it sees in chats
* **botaliases**: Allows for the bot to take in customized aliases (beyond `/bot`)
* [**chance**](https://github.com/hangoutsbot/hangoutsbot/wiki/Chance-Plugin):
  users can roll a dice and flip coins
* [**cleverbot**](https://github.com/hangoutsbot/hangoutsbot/wiki/Cleverbot-Plugin):
  implements (unofficially) [Cleverbot](http://www.cleverbot.com/) replies to user messages
* [**convmem**](https://github.com/hangoutsbot/hangoutsbot/wiki/Conversation-Memory-Plugin): Uses the bot memory to store relevant information on all conversations
* [**convtools**]
    (https://github.com/hangoutsbot/hangoutsbot/wiki/Conversation-Tools-Plugin): 
  add users and create conversations
* [**convtools_invitations**](https://github.com/hangoutsbot/hangoutsbot/wiki/Conversation-Invitations-Plugin): Invite users to chats
* [**default**](https://github.com/hangoutsbot/hangoutsbot/wiki/Default-Commands-Plugin):
  standard set of commands that can be used for bot administration and testing
* [**dnd**](https://github.com/hangoutsbot/hangoutsbot/wiki/DND-Plugin): 
  sets *Do Not Disturb* status, used by plugins: **mentions**, **subscribe**
* [**easteregg**](https://github.com/hangoutsbot/hangoutsbot/wiki/Hangouts-Easter-Eggs-Plugin):
  delight (annoy) users with ponies and pitchforks!
* **example_memory**: example plugin that demonstrates bot user and conversation memory
* **example_printrenames**: example plugin that watches conversation renames
* **example_watchmembers**: example plugin that watches users joining and leaving
* [**image_linker_reddit**](https://github.com/hangoutsbot/hangoutsbot/wiki/Image-Linker:-Reddit-Plugin):
  detects keywords and displays meme-related images (based on [Reddit Image Linker Bot]
    (http://www.reddit.com/r/image_linker_bot/comments/2znbrg/image_suggestion_thread_20/)) 
* **image_links**: detects user-posted image links and attaches the image 
  (works with [imgur](https://imgur.com) links too!)
* [**image_memegenerator**](https://github.com/hangoutsbot/hangoutsbot/wiki/Image-Linker:-Meme-Generator-Plugin): 
  searches and returns related meme from http://memegenerator.net/
* [**image_screenshot**](https://github.com/hangoutsbot/hangoutsbot/wiki/Image-Screenshot-Plugin): 
  take screenshots of urls (with the [phantomjs](http://phantomjs.org/) headless web-browser)
* [**lookup**](https://github.com/hangoutsbot/hangoutsbot/wiki/Lookup-Plugin):
  search a linked google spreadsheet and return the row
* [**lottery**](https://github.com/hangoutsbot/hangoutsbot/wiki/Lottery-Plugin):
  administrators can create and run "lucky draws" for users
* [**mentions**](https://github.com/hangoutsbot/hangoutsbot/wiki/Mentions-Plugin):
  receive an alert when somebody @mentions your name or nickname
* [**monitoradds**](https://github.com/hangoutsbot/hangoutsbot/wiki/Monitoradds-Plugin):
  warn non-admin/*mod* users who add others into group hangouts 
* [**namelock**](https://github.com/hangoutsbot/hangoutsbot/wiki/Namelock-Plugin):
  lock the title of any group conversation and prevent users from changing it
* [**reprocessor**](https://github.com/hangoutsbot/hangoutsbot/wiki/Reprocessor-Plugin): For developer use, gives messages 'context' that can be retrieved for post-sending instructions
* [**restrictedadd**](https://github.com/hangoutsbot/hangoutsbot/wiki/Restricted-Add-Plugin): 
  only authorised users can add the bot into a conversation
* **simplewikipedia**: retrieve info from wikipedia with `/bot wiki <term>`
* [**simplytranslate**](https://github.com/hangoutsbot/hangoutsbot/wiki/Simply-Translate-Plugin): 
  translate any sentence with Google Translate integration
* [**slack**](https://github.com/hangoutsbot/hangoutsbot/wiki/Slack-Plugin): Sync hangouts messages with slack messages (including Syncouts)
* **starter**: basic set of tools and functionality to get the bot running
* [**subscribe**](https://github.com/hangoutsbot/hangoutsbot/wiki/Subscribe-Plugin):
  receive alerts when specific keywords are said in a chat
* [**syncrooms**](https://github.com/hangoutsbot/hangoutsbot/wiki/Syncouts-Plugin): relay messages
  between different conversation groups
  * [**syncrooms_config**]
      (https://github.com/hangoutsbot/hangoutsbot/wiki/Syncouts-Plugin#managing-syncouts-via-bot-commands): 
    attach/detach conversation to syncouts using bot commands
  * [**syncrooms_autotranslate**]
      (https://github.com/hangoutsbot/hangoutsbot/wiki/Syncouts-Plugin#automatic-translation-in-syncout-rooms): 
    automatic translation of chats between conversation groups
* **tldr**: Set a tldr for a chat using `/bot tldr <message>` (View using `/bot tldr` and clear using `/bot tldr clear`)
* **urbandict**: get definitions from the creative users at http://www.urbandictionary.com 
  with `/bot urbandict <term>`
* **wolframalpha**: Query [WolframAlpha](http://www.wolframalpha.com/) using `/bot ask <term>`. Be sure to grab an API key from the [website](http://products.wolframalpha.com/api/)

developer's note: actual plugin files are matched to their names above, thus the source file for the **default** plugin is named default**.py** in the `plugins/` folder