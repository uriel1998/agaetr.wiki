# Installation Guide

## Prerequisites

### System Requirements

agaetr is designed for Linux-like systems and requires the following standard tools that are typically already installed or easily available from your distribution:

#### Essential System Tools
- [python3](https://www.python.org) - Python 3.x interpreter
- [bash](https://www.gnu.org/software/bash/) - Bash shell
- [wget](https://www.gnu.org/software/wget/) - Web content retrieval
- [curl](http://en.wikipedia.org/wiki/CURL) - Command line HTTP client
- [gawk](http://www.gnu.org/software/gawk/manual/gawk.html) - GNU AWK
- [grep](http://en.wikipedia.org/wiki/Grep) - Text pattern matching
- [sed](https://en.wikipedia.org/wiki/Sed) - Stream editor

#### Content Processing Tools
- [detox](https://linux.die.net/man/1/detox) - File name sanitization
- [xmlstarlet](https://xmlstar.sourceforge.net/) - XML processing
- [imagemagick](https://www.imagemagick.org/) - Image manipulation
- [lynx](https://lynx.invisible-island.net/) - Text-based web browser
- [pandoc](https://pandoc.org/) - Document converter
- [html-xml-utils](https://www.w3.org/Tools/HTML-XML-utils/README) - HTML/XML utilities
- [pup](https://github.com/EricChiang/pup) - Command-line HTML parser
- [go-sendxmpp](https://salsa.debian.org/mdosch/go-sendxmpp) - XMPP/Jabber message sender for the optional XMPP output

#### Package Management
- [pipx](https://pipx.pypa.io/stable/installation/) - Python application installer

On Debian/Ubuntu systems, install most dependencies with:

```bash
sudo apt install xmlstarlet html-xml-utils pandoc lynx imagemagick detox \
    python3 bash wget gawk grep curl sed pipx python3-platformdirs \
    python3-configargparse python3-requests python3-feedparser python3-bs4 pup \
    go-sendxmpp
```

### Python Dependencies

It is strongly recommended to use your package manager's Python packages when possible. The above `apt` command includes the most common ones.

If using pip/pipx is necessary, install in this order:

1. **Using system packages (preferred):**
   ```bash
   sudo apt install python3-platformdirs python3-configargparse \
       python3-requests python3-feedparser python3-bs4
   ```

2. **Using virtual environment (if system packages unavailable):**
   ```bash
   cd /path/to/agaetr
   python3 -m venv agaetr-env
   source agaetr-env/bin/activate
   pip install -U pip
   pip install -r requirements.txt
   ```

3. **Using pipx for specific tools:**
   ```bash
   pipx install shaarli-client
   pipx install wallabag-client
   pipx install toot
   ```

## Installation Steps

### 1. Download agaetr

Clone or download the repository to your preferred directory:

```bash
git clone https://github.com/uriel1998/agaetr.git
cd agaetr
```

Or download and extract a release archive to your chosen location.

### 2. Create Directory Structure

Create the necessary configuration and data directories:

```bash
mkdir -p $HOME/.config/agaetr
mkdir -p $HOME/.local/share/agaetr
```


### 3. Install Configuration Files

Copy the sample configuration file:

```bash
cp agaetr.ini $HOME/.config/agaetr/agaetr.ini
```


### 4. Set Executable Permissions

Make the main scripts executable:

```bash
chmod +x agaetr_parse.py
chmod +x agaetr_send.sh
chmod +x agaetr.sh
chmod +x muna.sh
chmod +x hooty.sh
chmod +x bookmark.sh
```

### 5. Configure Service Scripts

Any service you want to use needs to have a symlink created from the "avail" directory to the "enabled" directory.

#### For Output Services

Example - to enable Mastodon posting:
```bash
ln -s $PWD/out_avail/toot.sh $PWD/out_enabled/toot.sh
```

Available output services:
- `bluesky.sh` - Bluesky social network
- `daily_posts.sh` - Daily post compilation
- `email.sh` - Email notifications
- `jpg_capture.sh` - Screenshot capture as JPG
- `matrix.sh` - Matrix posting via Maubot webhook
- `pdf_capture.sh` - Web page capture as PDF
- `pixelfed.sh` - Pixelfed image sharing
- `png_capture.sh` - Screenshot capture as PNG
- `rss_gen.sh` - RSS feed generation
- `shaarli.sh` - Shaarli bookmarking
- `toot.sh` - Mastodon posting
- `tumblr.sh` - Tumblr posting
- `wallabag.sh` - Wallabag read-later
- `wayback.sh` - Internet Archive
- `xmpp.sh` - XMPP/Jabber posting via `go-sendxmpp`

#### For URL Shortening Services

Example - to enable YOURLS:
```bash
ln -s $PWD/short_avail/yourls.sh $PWD/short_enabled/yourls.sh
```

Available shortening services:
- `yourls.sh` - YOURLS self-hosted shortener

You may use as many output options as desired; choose 0 or 1 shortening service.

## Initial Configuration

### 1. Edit Configuration File

Edit `$HOME/.config/agaetr/agaetr.ini` to configure your settings. The file contains:

- **Default settings** for all feeds (content warnings, sensitivity)
- **Service configurations** for each platform you want to use
- **Feed definitions** for RSS sources you want to process
- **Content warning rules** for automated content moderation


## Next Steps

After installation:

1. **Configure Services**: Set up API keys and authentication for the social media platforms you want to use. See [Services Setup](Services-Setup.md).

2. **Set Up Feeds**: Configure your RSS feeds and content options. See [Setting Up Feeds](Setting-Up-Feeds.md).

3. **Test Operation**: Try pulling and pushing a few items manually before setting up automation.

4. **Set Up Automation**: Consider setting up cron jobs for regular operation. See [Usage](Usage.md) for details.
