## 3. Prerequisites

These are probably already installed or are easily available from your distro on linux-like distros:  

* [python3](https://www.python.org)  
* [bash](https://www.gnu.org/software/bash/)  
* [wget](https://www.gnu.org/software/wget/)  
* [gawk](http://www.gnu.org/software/gawk/manual/gawk.html)  
* [grep](http://en.wikipedia.org/wiki/Grep)  
* [curl](http://en.wikipedia.org/wiki/CURL)  
* [sed](https://en.wikipedia.org/wiki/Sed)
* [detox](https://linux.die.net/man/1/detox)
* [xmlstarlet](https://xmlstar.sourceforge.net/)
* [imagemagick](https://www.imagemagick.org/)
* [lynx](https://lynx.invisible-island.net/)
* [pandoc](https://pandoc.org/)
* [html-xml-utils](https://www.w3.org/Tools/HTML-XML-utils/README)
* [pup](https://github.com/EricChiang/pup)  
* [pipx](https://pipx.pypa.io/stable/installation/)

On Debian/Ubuntu systems, you should be able to snag all these with:

`sudo apt install xmlstarlet html-xml-utils pandoc lynx imagemagick detox python3 bash wget gawk grep curl python3 pup`

### Python dependencies / pipx

It is recommended that you use your your package installer's python packages as much as possible to install python dependencies.  On Debian/Ubuntu, this can be as easy as:

* `sudo apt install pipx python3-platformdirs python3-configargparse python3-requests python3-feedparser python3-bs4`

If you do not, you should create a virtualenv for this project, as there are a number
of python dependencies.  In the directory for `agaetr`:

```
python3 -m venv .
source bin/activate
pip install -U pip
pip install -r requirements.txt
```

It is recommended that you use `pipx` or similar tool or your package installer's python packages to the extent possible to install senders and helpers.

## 4. Installation

Clone or download the repository to the directory of your choice. Then:

* Edit `agaetr.ini` (see instructions below)

* Move configuration files and set executable bits.

```
mkdir -p $HOME/.config/agaetr
mkdir -p $HOME/.local/agaetr
cp $PWD/agaetr.ini $HOME/.config/agaetr
sudo chmod +x $PWD/agaetr_parse.py
sudo chmod +x $PWD/agaetr_send.sh
sudo chmod +x $PWD/agaetr.sh
sudo chmod +x $PWD/muna.sh
```

You will need some variety of posting mechanism and optionally an URL
shortening mechanism. See [Services Setup](#5-services-setup) for details.

Any service you would like to use needs to have a symlink made from the "avail"
directory to the "enabled" directory. For example:

* `ln -s $PWD/short_avail/yourls.sh $PWD/short_enabled/yourls.sh`

You may use as many "out" options as you care to; choose 0 or 1 shortening
services.
