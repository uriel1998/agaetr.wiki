use_kitty= <- don't need now
save_directory=
show_links= <- don't need now
clean_links=
show_images= <- don't need now




`# -- Bookmarks ---------------------------------------------------------`  
`bookmark-cmd "~/.newsboat/bookmark.sh"`  
`bookmark-interactive yes`  
`bookmark-autopilot no` 
### Bookmarking Helpers

#### GUI browser (output)

Uses XDG-OPEN; no configuration should be needed.  *However*, there are additional
examples to show how you can make more outputs so you can choose your GUI browser.
One is included specifically for Firefox and for Chromium, there's also a "work
browser" one showing an example of where I have it open a specific profile with Waterfox.

If you're looking at how to adapt this for your own use case, these are probably
the ones to look at.

#### Save to Surfraw / Elinks Bookmark file (output)  

Examples to show the different paths; this is essentially the "default" bookmarking
behavior of newsbeuter/newsboat.  They have almost identical formats.

#### Submit to the Wayback Machine (output)  

While there is an official client, I wrote this using curl calls and [API Keys](https://archive.org/account/s3.php).
You need an account there to get your own API keys.  Place them into `agaeter.ini`, or export `WAYBACK_SECRET` and `WAYBACK_ACCESS` as environment variables.

#### Mastodon via toot (output)  

Install and set up [toot](https://github.com/ihabunek/toot/).  If `toot` is not in
your `$PATH`, then you need to place the location of the binary into `agaetr.ini`.

#### todo.txt / todoman (output)  

This actually has integrations for two different todo systems, both [Todo-txt](http://todotxt.org/) and [todoman](https://github.com/pimutils/todoman),
depending on what is available and installed. It will try `todo-txt` first. It will
add a task made up of the title and the URL. This is a good example of where adding
a description during the bookmark creation process is very useful.

### Shaarli (output) *

Saves the URL to your Shaarli instance.

Install and set up the [Shaarli-Client](https://github.com/shaarli/python-shaarli-client).
Make sure you set up the configuration file for the client properly. Place the
location of the binary into `agaetr.ini` or into your $PATH.

#### Wallabag (output)

Saves the article to a Wallabag instance.

Install and set up [Wallabag-cli](https://github.com/Nepochal/wallabag-cli). If
`wallabag` is not in your `$PATH`, then use the `agaetr.ini` to specify its location.
Note that shorteners and wallabag don't get along all the time.

#### Capture to JPG/PNG/PDF (output)

Utilizes [cutycapt](http://cutycapt.sourceforge.net/). If [detox](http://detox.sourceforge.net/) is in
`$PATH`, it will be used to sanitize the title string for use as a filename (you want this). Saves
the output in the XDG download directory, usually `$HOME/Downloads`, which it finds
using `xdg-user-dir`, which is *probably* already installed on your system. If that fails
for any reason, falls back to writing the file to `$HOME`.

#### Send to email (output)  *

*DO NOT BACKGROUND THIS ONE*

Uses [mutt](http://www.mutt.org/) for sending the email, and if it finds my
[pplsearch](https://github.com/uriel1998/ppl_virdirsyncer_addysearch) address book
helper.  Otherwise sends to the email address specified on line 12 of the script.

It will also attach the body of the article as plain text.  There are three ways
demonstrated in the script (lines 21-28) itself - using lynx, using pandoc, and
a horribly convoluted bespoke filter which uses [hxclean and hxnormalize and hxunent](https://packages.debian.org/jessie/html-xml-utils) from html-xml-utils, [htmltidy](https://htmltidy.net/), [iconv](https://en.wikipedia.org/wiki/Iconv), and sed.

The default is to use `lynx`.  

