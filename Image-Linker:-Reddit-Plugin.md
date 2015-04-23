Requires plugin: **image_linker_reddit** (subfolder)

Detects specific keyword and displays a specific meme-related image for it. It is inspired by the
  [Reddit Image Linker Bot](http://www.reddit.com/r/image_linker_bot/comments/2znbrg/image_suggestion_thread_20/).

The keywords must be appended with a valid image extension (.jpg, .gif, .png, .bmp) e.g. `ok.jpg` will display
  the meme image associated for the keyword "ok".

# Admin Commands

`/bot redditmemeword <keyword>`
* tests a `<keyword>` without the need for the image extension

# Extra File: `sauce.txt`

The plugin subfolder contains a `sauce.txt` file which contains the list of trigger words and image links.
  The content is derived from the source of the [Image Suggestion Thread]
    (http://www.reddit.com/r/image_linker_bot/comments/2znbrg/image_suggestion_thread_20/).
