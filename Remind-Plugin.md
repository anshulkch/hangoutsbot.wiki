Requires plugin: **remind**

`/bot remindme <time> <message>` Will send you a 1-to-1 hangout with <message> in <time> minutes.

`/bot remindall <time> <message>` Will send the group a message <message> in <time> minutes.

Note: You can use decimals and scientific notation (in the python form 15E4 as 150000) for the delay.

Max float is 1.7976931348623157e+308, so it can go out to 2.97*10^32 weeks in the future, but this plugin currently only accepts minutes as the units.