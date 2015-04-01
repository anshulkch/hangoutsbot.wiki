Requires plugin: **lookup**

**NOTE: If you do not [publish your Sheet](https://support.google.com/docs/answer/37579?hl=en), you will only be able to access the first 100 rows of your Sheet**

`/bot lookup <keyword>`
* Used in conjunction with a **published** Google Spreadsheet
* Need to enable in config: `spreadsheet_enabled`, `spreadsheet_url` and
  `spreadsheet_table_class`
  * `spreadsheet_table_class` appears to be always "waffle" - you can find this by opening a published 
    spreadsheet and examining the html `class` attribute for each row of the spreadsheet using Firebug,
    Chrome Developer Console, or similar tools.
* Will look up each row of a spreadsheet and if the keyword is found will
  return the whole row

# Working Example

Using this published [test spreadsheet](https://docs.google.com/spreadsheets/d/1vExwi1ScVHanVaYFy7W9EHblWiVs_OcL_C8H4GcAKfg/pubhtml?gid=0&single=true)

`config.json` fragment:
```
...,
"spreadsheet_enabled": true,
"spreadsheet_url": "https://docs.google.com/spreadsheets/d/1vExwi1ScVHanVaYFy7W9EHblWiVs_OcL_C8H4GcAKfg/pubhtml?gid=0&single=true",
"spreadsheet_table_class": "waffle",
...
```

Bot output:
```
User: /bot lookup dc
Bot: Results for keyword "dc":
Row 1: bdc | I | J | K | L | 
Row 2: dca | M | N | O | P | 
```