## 10. Usage

Standalone: /path/to/agaetr.sh [options]

*  --help:  show help
* --locations: print config and data locations
* --readme: display the README on the console
* --version: report version  
* --pull: draw in configured RSS sources
* --push: push out from queue
* --muna [URL]: unredirect a URL
* --url [URL] --description [text]: add single url to outbound queue

### IMPORTANT NOTE ABOUT CRON

**If you run `agaetr` as a cron job, ensure that the cron job is
run as the user (and with the environment) you used to set up the
online services.**  
