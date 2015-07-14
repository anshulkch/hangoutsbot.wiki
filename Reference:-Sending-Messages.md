```
bot.send_message_parsed('<conversation id>', '<string>', context=None)
```
* sends `<string>` to specified `<conversation id>`
* `<string>` can contain simple html formatting and basic markdown

```
bot.send_html_to_conversation('<conversation id>', '<string>', context=None):
```
* sends `<string>` to specified `<conversation id>`
* `<string>` can contain simple html formatting and basic markdown

```
bot.send_html_to_user('<user id>', '<string>', context=None):
```
* sends `<string>` to specified `<user id>` as long as the user already has a one-on-one 
  conversation with the bot
* `<string>` can contain simple html formatting and basic markdown

# Legacy

Functions listed in this section are no longer supported and should not be used in new plugins
and extension.

```
bot.external_send_message(conversation_id, text)
bot.external_send_message_parsed(conversation_id, html)
```
* legacy functionality to send messages to a conversation
* used by some sinks/hooks 
