Requires plugin: **lookup**

**NOTE: If you do not [publish your Sheet](https://support.google.com/docs/answer/37579?hl=en), you will only be able to access the first 100 rows of your Sheet**

`/bot lookup [<MAX] <keyword>`
* Used in conjunction with a **published** Google Spreadsheet
* Need to enable in config: `spreadsheet_enabled` and `spreadsheet_url`
* Will look up each row of a spreadsheet and if the keyword is found will
  return the whole row
* if <MAX is specified, the lookup will return rows up to the MAX integer specified. (Default = 5)
* As of 2.6, `spreadsheet_enabled` and `spreadsheet_url` can be defined on a conversation-level config

# Working Example

Using this published [test spreadsheet](https://docs.google.com/spreadsheets/d/1vExwi1ScVHanVaYFy7W9EHblWiVs_OcL_C8H4GcAKfg/pubhtml?gid=0&single=true)

`config.json` fragment:
```
...,
"spreadsheet_enabled": true,
"spreadsheet_url": "https://docs.google.com/spreadsheets/d/1vExwi1ScVHanVaYFy7W9EHblWiVs_OcL_C8H4GcAKfg/pubhtml?gid=0&single=true",
...
```

Bot output:
```
User: /bot lookup dc
Bot: Results for keyword "dc":
Row 1: bdc | I | J | K | L | 
Row 2: dca | M | N | O | P | 
```