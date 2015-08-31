Attention: work in progress, software not yet uploaded

Plugin that can be useful for integrating surveillance systems, webcams and domotics systems into hangoutsbot.
These systems will typically generate email notifications. This plugin acts as a simple local smtp relay and intercepts messages in order to insert them (and their attached pictures) in the hangouts conversation.

If camera's are connected, typing the name of the camera will grab a new .jpg snapshot from the camera and insert it into the conversation.

This plugin has been tested only with a Synology Surveillance station, together with Apexis J webcams. It should however work with any system that generates email notifications.

Some notifications can trigger an action on a Domotics system (currently only http/https get methods with basic authentication are supported for this).

# User Commands

`/bot interceptCamMail`

* Let the current conversation `<convid>` receive alarms from the surveillance system

# Admin Commands

`/bot chatreset [<optional conv id>]`

* Removes an API instance for a supplied `<conv id>` or the current conversation, if it exists
* Effectively restarts a cleverbot conversation from a blank slate

# Settings in `config.json`

```
"extsmtpuser"       : "name_of_mybot@gmail.com"
"extsmtppwd"        : "botsmtppassword" # recommend to use an app password (and 2 factor authentication)
"cammailcid"        : "Umyconversationid45dsseAQ"
"alarmsysurl"       : "http://10.10.10.32/AlarmLoadedFlag"
"alarmnoturl"       : "http://10.10.10.32/%(location)s/pulse"
"alarmsysusr"       : "camera",
"alarmsyspwd"       : "mypassword",
"alarmsubjectformat": { "regexp": "(.*) (.*)( (.*))*", "locationindex": 2 } # second word of subject is location
"alarmsysoffregexp" : "value=\"0\""
"campwd"            : "myCAMpassword"
"camusr"            : "CAMdmin"
                       # list of direct camera url's for grabbing life jpeg snapshots
"camurls"           : { 'backcam'   : 'http://10.10.10.31:27116/snapshot.cgi',
                        'frontcam'  : 'http://10.10.10.33:27118/snapshot.cgi'
                      }
```