### Shorteners and Archivers

#### YOURLS  

Uses `curl` to make the API call.  Go to your already functional [YOURLS](https://yourls.org/) instance.  Get the API key (secret signature token) from the `Tools` page of your admin interface.  Place the URL of your instance and API key into `agaetr.ini`.  

`yourls_api =`  
`yourls_site =`  

#### WAYBACK MACHINE

We are using `curl` with API keys. Get [your keys for the Internet Archive here](https://archive.org/account/s3.php) and then place them in agaetr.ini like so:

wayback_access = ACCESS_KEY
wayback_secret = SECRET

If you put an access key in the INI file, that *turns on automatic archiving*.  To have those links appear in your social media post, you must *also* place into `agaetr.ini` whether your want archived links to `replace` the description, to `append` them to the description, have them be `separate` (the default), or to `ignore` them.

`ArchiveLinks = separate`

You may additionally symlink `wayback.sh` like any of the outbound parsers to have it be called that way, but it won't add the URL to the posts.

This *frequently* times out, and can take 1-3 minutes when it works properly.

### Outbound Senders

* Shaarli
* Wallabag
* Mastodon
* Bluesky
* Pixelfed
* Tumblr
* RSS     
* Email            
* Daily Post
* Wayback Machine

Note that each service has its own line in `agaetr.ini`.  Leave blank any
you are not using; adding additional services should follow the pattern shown.  

### Shaarli (output)

Install and set up the [Shaarli-Client](https://github.com/shaarli/python-shaarli-client). If you already have pipx, this can be as simple as `pipx install shaarli-client`. Make sure you set up the configuration file for the client properly. Place the
location of the binary into `agaetr.ini`.

If no configuration is specified in the ini, the default config in `$XDG_DATA_HOME/shaarli/client.ini` will be used.  

#### Wallabag (output)

Install and set up [Wallabag-cli](https://github.com/Nepochal/wallabag-cli).
If you already have pipx, this can be as simple as `pipx install wallabag-client`.
Place the location of the binary into `agaetr.ini`.

Note that shorteners and wallabag don't get along all the time.

#### Mastodon via toot  (output)

Install and set up [toot](https://github.com/ihabunek/toot/).  
If you already have pipx, this can be as simple as `pipx install toot`.
Place the location of the binary into `agaetr.ini`.

Specify the account to use (see all accounts with `toot auth`) in `agaetr.ini`:

`mastodon = username@mastodon.example.com`

#### Bsky via bsky (output)

We use [bsky](https://github.com/mattn/bsky) for Bluesky. You can download the
binary from the [releases](https://github.com/mattn/bsky/releases) page.

Install as per the directions, place the location of the binary into `agaetr.ini`.

Note that if you're specifying an alternate (self-hosted) AT host, that should go *before* the handle and password when performing the `login` command.

#### Pixelfed via toot (output)

Install and set up [toot](https://github.com/ihabunek/toot/).  
If you already have pipx, this can be as simple as `pipx install toot`.
Place the location of the binary into `agaetr.ini` if you have not already for
Mastodon.  Create a login for pixelfed as well (`toot login`).  Note the pixelfed
account name to send to using `toot auth`.  Place this in `agaetr.ini` like so:

`pixelfed = username@pixelfed.example.com`

This sender will *only* send if there is an image retrieved. Content warnings
and the like are applied.



#### Capture to JPG/PNG/PDF (output)

Utilizes [cutycapt](http://cutycapt.sourceforge.net/). If [detox](http://detox.sourceforge.net/) is in
`$PATH`, it will be used to sanitize the title string for use as a filename (you want this). Saves
the output to the directory specified in `save_directory=` in the ini file. 



#### Local Images For Tumblr, Daily Post, RSS, Email

* **IMPORTANT**: If you are wanting to post locally-hosted images in your posts (e.g. if you're using `hooty`, below, or something similar), you will need to install
[picgo](https://github.com/PicGo/PicGo-Core) as well.  Put the full path to `picgo` in `agaetr.ini`.


#### RSS via XMLStarlet (output)

Install [XMLStarlet](https://xmlstar.sourceforge.net/) which may be as easy as
`sudo apt install xmlstarlet` on Debian/Ubuntu.
In `agaetr.ini` specify the path for the resulting xml file and the link where it
will eventually be accessed from:
```
rss_output_path = /full/path/including/filename.xml
self_link = https://location.of.xml.example.com/output.xml

```
#### Email (output)

Fill in the appropriate bits in `agaetr.ini`.  The field `email_from` should be
one valid email address, the field `email_to` may contain multiple addresses separated
by a comma.

smtp_server =
smtp_port =
smtp_username =
smtp_password =
email_from =
email_to =

#### Tumblr (output)

Preferentially we use the python reimplementation of [gotumblr](https://github.com/admacro/gotumblr) found at [python_tumblr_poster](https://github.com/uriel1998/python_tumblr_poster). The configuration and environment variables for the python reimplementation are the same.  Follow the installation instructions for [python_tumblr_poster](https://github.com/uriel1998/python_tumblr_poster).  Place the environment variables and path to `run_tumblr.sh` (NOT the python file itself; that's so it'll pull in the venv created during installation) and where it writes the text file for posting in `agaetr.ini`.

```
gotumblr = /path/to/run_tumblr.sh
textmd = /path/to/where/it/writes/a/text/file/text.md
picgo = /usr/local/bin/picgo
TUMBLR_BLOG_NAME=blogname
TUMBLR_CONSUMER_KEY=see_readme_for_gotumblr
TUMBLR_CONSUMER_SECRET=see_readme_for_gotumblr
TUMBLR_OAUTH_TOKEN=see_readme_for_gotumblr
TUMBLR_OAUTH_TOKEN_SECRET=see_readme_for_gotumblr
```

#### Daily Post (output)

In `agaetr.ini` set up your *directory* for daily posts.

`daily_post = /path/to/directory`

It will create a markdown formatted text file of your links for each day, e.g.

`/path/to/dailypost/YYYYMMDD.md`

Additional processing and formatting is up to you. If you want YAML frontmatter or the like, you'll need to edit the sending script.
