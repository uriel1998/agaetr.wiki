Welcome to the agaetr wiki!

A modular system to take a list of RSS feeds, process them, and send them to
social media with images, content warnings, and sensitive image flags when
available.  Also includes an example of a daily post creator (such as for Postie and Wordpress) and a GUI poster, `hootie`.  Will shortly include the bookmarker from `newsbeuter_dangerzone` as well, so it's a set up once kind of thing.


`agaetr` is a modular system made up of several small programs designed to take
input (particularly RSS feeds) and then share them to various social media outputs.

This system is designed for *single user* use, as API keys are required.  Setting up multiple posters is a PITA, to be sure, but the idea is that once you've done that *once*, you can use it for `agaetr`, `mutt`, GUI tools, a bookmarker for `newsboat`, etc, without furthe

Tested with feeds from:

* [dlvr.it](https://dlvrit.com/)
* [shaarli](https://github.com/shaarli/Shaarli) instances (see note below)
* [Wordpress](https://wordpress.org/) (with preprocessing script)
* [TT-RSS](https://tt-rss.org/) (with preprocessing script)
* [Trakt.tv](https://trakt.tv)
* [DeviantArt](https://www.deviantart.com)
* [YouTube](https://youtube.com) (particularly public playlists, like favorites)
* [UPI](https://rss.upi.com/news/news.rss)

`agaetr`, through using [muna](actual link to muna, please!) #TODO can also *deobfuscate* incoming links and optionally shorten outgoing links.

This was created because pay services are expensive, and other options are
either limited or subject to frequent bitrot.

The modular structure is specifically designed so that it should be easy to
create a new module for additional services, as it relies on other programs
to do most of the posting. Therefore, if one posting tool dies, another can be
found and (relatively) easily swapped in without changing your whole setup.

`agaetr` is an anglicization of ágætr, meaning "famous".

Special thanks to Alvin Alexander, [whose post](https://alvinalexander.com/python/python-script-read-rss-feeds-database) got me on the right track.
