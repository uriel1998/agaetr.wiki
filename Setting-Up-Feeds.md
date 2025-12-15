## 6. Feeds Setup

Information about your feeds goes into `agaetr.ini`.  Each feed is marked by a header line `[Feed#]` with a different number for each feed.  Hopefully, that's it.  

If a feed is being preprocessed (see below) or you have the RSS as an
XML file, you can put the filename directly into `agaetr.ini`, **RELATIVE TO `$XDG_CONFIG_HOME/agaetr`**.  

The options are explained in [Feed Options](#8-feed-options) below.

For example:

```
[Feed1]
url = /relative_path_to_xml_file/my_xml_file.xml
sensitive = yes
ContentWarning = no
GlobalCW =

[Feed2]
url = https://ideatrash.net/feed
sensitive = yes
ContentWarning = yes
GlobalCW = ideatrash

```

## 7. Feed Preprocessing

While RSS is *supposed* to be a standard... it isn't. Too often there are unusual or irregular elements in an RSS feed.

While I've tried to make some of the more popular "odd" feeds - like YouTube and DeviantArt - work properly inside of `agaetr_parse.py`, I cannot check or code for every possibility.

If you have a feed with some unruly elements - such as the "Read more..." that Wordpress loves to put in my own feed, or how the "published articles" feed from tt-rss uses `<updated>` instead of `<pubDate>`, there is an option to put in a `sed` script or the like in `agaetr.ini`.  In this case, `src` is where the feed originally comes from, and `url` is where the processed feed goes to be picked up by `agaetr_parse.py`.  These three must be in this order: `src`, `cmd`, `url`, one per line, as below.

```
[Feed4]
src = https://ideatrash.net/feed
cmd = sed 's/<div class="more-link-wrapper">.*\]\]><\/description>/\]\]\><\/description>/g'
url = /relative/path/to/xml/filename.xml
```

Again, you can specify the output filename for the feed location in `agaetr.ini`. This allows the use of the preprocessor without changing anything else.

This isn't meant to be a comprehensive "fix" so much as an example to help get you started with your own unruly feeds.

### Note about Shaarli feeds

Please note that if you're importing a Shaarli feed, you will probably want to toggle "RSS direct links" in the Preferences menu, otherwise it links directly to your Shaarli, not to the thing your Shaarli is pointing at.

## 8. Feed Options

There are two places to configure feed options in `agaetr.ini`.

In the default block, you can define the (duh) default options. For social media accounts that support content warnings and sensitive image markers (like Mastodon) you can configure if images are "sensitive" by default, whether the posts from `agaetr` are marked with content warning by default, and what strings (in the post title or tags) will *always* trigger the content warning.

*Note*: Images are marked as sensitive if the content warning is triggered.

```
Sensitive = no
ContentWarning = no
GlobalCW = RSS-fed
# These ALWAYS trigger a content warning
filters =
#filters = politics blog sex bigot supremacist nazi climate
```

In each feed's configuration, you can choose the default for *that feed*. For example, in *Feed1* below, images are marked sensitive, but there is *not* a content warning for any items in the feed.  

In *Feed2* below, all images are marked sensitive and all posts are marked with a content warning of "ideatrash".  It will also mark the content warning with any other tags the post may have.

In *Feed3* below, images are only marked sensitive if they are triggered by a content warning (from the "filter" line in the *Default* section), otherwise there are no content warnings and images are presented normally.

```
[Feed1]
url = /feeds/ideatrash_parsed.xml
sensitive = yes
ContentWarning = no
GlobalCW =

[Feed2]
url = https://ideatrash.net/feed
sensitive = yes
ContentWarning = yes
GlobalCW = ideatrash

[Feed3]
url = https://ideatrash.net/feed
sensitive = no
ContentWarning = yes
GlobalCW =

# If a path, it must be relative to $XDG_DATA_HOME/agaetr and begin with a slash
# $XDG_DATA_HOME *is* different if you're using Flatpak!
# note the source and command.
[Feed4]
src = https://ideatrash.net/feed
cmd = sed 's/<div class="more-link-wrapper">.*\]\]><\/description>/\]\]\><\/description>/g'
url = /relative/path/to/xml/filename.xml

```

## 9. Advanced Content Warning

If you need ideas for what tags/terms make good content warnings, the file `cwlist.txt` is included for your convenience. Because of how it matches, a filter of "abuse" should catch "child abuse" and "sexual abuse", etc. However, it matches whole words, so "war" should *not* catch "bloatware" or "warframe".

The advanced content warning system is configured in the `agaetr.ini` as well, following a similar format to the feeds:

```
[CW9]
keyword = social-media
matches = facebook twitter mastodon social-media online
```

The "keyword" is what is outputted as the content warning, the space-separated line after matches is what strings will trigger that keyword as a content warning.  This will work on *all* feeds where `ContentWarning = yes` is configured.

### The keyword should **NOT** be a potentially sensitive word itself.
