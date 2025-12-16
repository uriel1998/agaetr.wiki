ookmarker - Newsboat Integration

The bookmarker tool provides seamless integration between newsboat (formerly newsbeuter) and agaetr's social media posting framework. It allows you to quickly share articles directly from your RSS reader to multiple social media platforms.
 

## Installation and Setup

### Prerequisites

**Required Tools**:
- [newsboat](https://newsboat.org/) - RSS/Atom feed reader
- [fzf](https://github.com/junegunn/fzf) - Fuzzy finder for interactive selection
- Configured agaetr services in `out_available/`
- All standard agaetr dependencies


**Installation on Debian/Ubuntu**:
```bash
sudo apt install newsboat fzf
```

### Making Bookmarker Executable

```bash
chmod +x bookmark.sh
```

### File Placement

Place `bookmark.sh` in a location accessible to newsboat:

**Option 1 - Newsboat directory**:
```bash
cp bookmark.sh ~/.newsboat/bookmark.sh
chmod +x ~/.newsboat/bookmark.sh
```

**Option 2 - System PATH**:
```bash
cp bookmark.sh ~/bin/bookmark.sh
chmod +x ~/bin/bookmark.sh
# Update newsboat config accordingly
```

### Newsboat Configuration

Configure newsboat to use the bookmarker by adding these lines to your newsboat config file (`~/.newsboat/config`):

`# -- Bookmarks ---------------------------------------------------------`  
`bookmark-cmd "/path/to/bookmark.sh"`  
`bookmark-interactive yes`  
`bookmark-autopilot no` 


## Usage Workflow

### Basic Usage in Newsboat

1. **Navigate to Article**: Use newsboat to browse your RSS feeds and find an interesting article
2. **Activate Bookmarker**: Press `Ctrl-B` (default bookmark key) while viewing an article
3. **Review Content**: The bookmarker displays pre-filled information from newsboat
4. **Enhance Description**: Add personal commentary or modify the description
5. **Select Services**: Use the fzf interface to choose posting destinations (press TAB to multi-select)
6. **Confirm and Post**: Review final content and confirm posting



## Advanced Features

### Automatic Title Fetching

If newsboat doesn't provide a title, the bookmarker automatically fetches it from the webpage:

```
No title provided, fetching from webpage...
Retrieved title: "Revolutionary AI Model Achieves Human-Level Reasoning"
```

### Content Processing Pipeline

The bookmarker follows the same content processing pipeline as agaetr:

1. **URL Deobfuscation**: Uses muna to clean and expand URLs
2. **Metadata Extraction**: Retrieves OpenGraph tags and page information
3. **Image Detection**: Finds and processes associated images
4. **Content Warning Application**: Applies agaetr's content warning rules
5. **Service Distribution**: Posts to selected services with appropriate formatting

 
