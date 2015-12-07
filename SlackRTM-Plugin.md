# SlackRTM plugin using Slack's Real Time Messaging API

## Features

* fast sync response using Slack's Real Time Messaging API, no need for Incoming Webhooks, ...
* syncing Slack channels **and** private groups to Hangouts
* syncing one channel/group to **more than one** Hangout, thus opening the possiblity to **bridge** even more than 2 Hangouts to one great conversation.
* syncing shared images by uploading images shared in Slack to Hangouts and posting the URL of images shared in Hangouts to Slack (where Slack's URL preview does the remaining work)
* runtime configurable including creation/reconfiguration/shutdown of syncs.

## Installation

Besides hangupsbot's default dependencies, the slackrtm plugin needs:

* python-slackclient >= 0.16 (must be python3 compatible!)
* websocket >= 0.34 (should come automatically as dependency of python-slackclient)
* emoji >= 0.3.8

## Configuration

You have to add a section in config.json

    "slackrtm": [{
      "name": "Name",
      "key": "API-Key",
      “admins”: [ “UserID”, “UserID”, … ]
    }]

* Name: The name of your Slack team as you want to use it for runtime commands and logging
* API-Key: The API-Key from Slack for the botuser you want to use. As botusers have limited features, I suggest to use a **real** user especially created for this purpose. In this case you have to login once with that user and retrieve a Web-API key from https://api.slack.com/web . The username of that Slack user or bot will be called _hobot_ from now on.
* UserID: The Slack user id of the user, that is allowed to run commands limited for admins of the sync bot. If your bot is already running, you can ask him for your own id with `@hobot whoami` or you can search the user's id in https://api.slack.com/methods/users.list -> Test. You can specify multiple admin users as shown above.

You can list multiple teams re-using the complete `{"name": "...", “key": "...", "admins": []}` block, seperated by comma.

## Commands

The slackrtm plugin supports many commands to create/configure/shutdown syncs during runtime. The commands can be sent from Slack or from the synced Hangout. All commands are persistent: created syncs are stored in hangupsbot's memory.json and restarted when hangupsbot restarts. Similar shutting down a sync will remove the corresponding entry from memory.json. All commands with sensible meaning (changing runtime config, listing hangout membership, ...) are for admins only. Simple commands can be used by all Slack users.

### Slack

For all commands sent from Slack to the running bot, you have to address him with `@hobot <command>`. Commands that are limited to admins can only be invoked by users who's Id is listed in this team's admin section of config.json (s.a.). You can get the list of commands available in Slack with `@hobot help`.

* `@hobot whereami` ​tells you the current channel/group id
* `@hobot whoami` ​tells you your own user id
* `@hobot whois @username` tells you the user id of @username
* `@hobot admins` lists the slack users with admin priveledges
* `@hobot hangoutmembers` lists the users of the hangouts synced to this channel
* `@hobot hangouts` lists all connected hangouts (only available for admins, use in DM with hobot suggested)
* `@hobot listsyncs` lists all runnging sync connections (only available for admins, use in DM with hobot suggested)
* `@hobot syncto HangoutId [shortname]` starts syncing messages from current channel/group to specified Hangout (specified by the Hangout's Id as listed by the `hangouts` command), if `shortname` given, messages from the Hangout will be tagged with shortname instead of Hangout title (only available for admins)
* `@hobot disconnect HangoutId` stops syncing messages from current channel/group to specified Hangout (only available for admins)
* `@hobot setsyncjoinmsgs HangoutId [true|false]` enable/disable messages about joins/leaves/adds/invites/kicks in synced Hangout/channel, default is enabled (only available for admins)
* `@hobot sethotag HangoutId [HOTAG|none]` set the tag, that is displayed in Slack for messages from that Hangout (behind the user's name), default is the hangout title when sync was set up, use "none" if you want to disable tag display  (only available for admins)
* `@hobot setimageupload HangoutId [true|false]` enable/disable upload of shared images in synced Hangout, default is enabled (only available for admins)

### Hangouts

The commands, provided by this plugin from Hangouts follow the hangupsbot command scheme. You can get help about each command with `/bot help command` and get a list of all available commands with `/bot help`. Currently **all** commands available from Hangouts for slackrtm are for admins only.

* `/bot slacks` list all configured slack teams
* `/bot slack_channels <teamname>` list all slack channels available in specified slack team
* `/bot slack_listsyncs` list current conversations we are syncing
* `/bot slack_syncto <teamname> <channelid>` start syncing the current hangout to a given slack team/channel (specified by Id, as listed by the `slack_channels` command)
* `/bot slack_disconnect <teamname> <channelid>` stop syncing the current hangout with given slack team and channel
* `/bot slack_setsyncjoinmsgs <teamname> <channelid> {true|false}` enable or disable sending notifications any time someone joins/leaves/adds/invites/kicks
* `/bot slack_setimageupload <teamname> <channelid> {true|false}` enable/disable image upload between the synced conversations
* `/bot slack_hotag <teamname> <channelid> {<tag>|none}` sets the identity of current hangout when syncing this conversation (default: title of this hangout when sync was set up, use 'none' to disable tagging)
