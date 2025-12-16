
Each component is designed to be independent and replaceable. If one posting tool becomes unavailable, you can swap in another without changing your entire setup. The modular structure makes it easy to:
- Add new services
- Replace existing services
- Test different configurations
- Maintain individual components

### Pay Service Alternative
This system was created because paid services are expensive, and free alternatives are often limited or subject to frequent changes. By using open-source tools and standard APIs, agaetr provides a stable, self-hosted alternative.

### Template-Based Extension
The service wrappers are written in straightforward BASH scripting specifically so future users can use them as templates for other tools or new services with minimal knowledge requirements.

## System Flow

### High-Level Data Flow

```
RSS Feeds → Pull Phase → Queue → Push Phase → Output Services
    ↓
Preprocessing (optional)
    ↓
Content Analysis
    ↓
Duplicate Detection
    ↓
Storage & Queuing
```

### Detailed Processing Flow

#### 1. Input Phase
Input comes from two sources:
- **RSS feeds**: Configured feeds pulled automatically
- **Single URLs**: Added manually via command line

#### 2. Pull Phase (`agaetr_parse.py`)
- Fetches configured RSS feeds from URLs or files
- Applies preprocessing commands if configured
- Parses feed content and extracts:
  - Title
  - Description/summary
  - Publication date
  - Original URL
  - Author information
  - Any embedded images
- Checks for duplicate entries
- Stores new entries in the queue

#### 3. Queue Management
- Items are stored in the data directory with timestamps
- Oldest items are processed first (FIFO queue)
- Duplicate detection prevents reposting
- Queue persists across restarts

#### 4. Push Phase (`agaetr_send.sh`)
- Retrieves oldest queued item
- Processes the URL through muna for deobfuscation
- Fetches OpenGraph tags and additional metadata
- Identifies and downloads associated images
- Generates alt-text for images (if AI service configured)
- Applies content warning rules
- Distributes to all enabled output services
- Archives the processed item

#### 5. Output Distribution
- Each enabled service receives standardized data
- Services handle their own formatting and posting
- Multiple services can process the same item simultaneously
- Failures in one service don't affect others

## Technical Architecture

### Core Components

#### Main Controller (`agaetr.sh`)
- Command-line interface and argument parsing
- Coordinates between pull and push phases
- Manages configuration and environment setup
- Provides utility functions and help

#### RSS Parser (`agaetr_parse.py`)
- Python-based RSS/Atom feed parser
- Handles various feed formats and encodings
- Implements duplicate detection
- Manages feed preprocessing
- Stores parsed data in standardized format

#### Content Processor (`agaetr_send.sh`)
- Bash-based content processing engine
- URL deobfuscation via muna integration
- OpenGraph metadata extraction
- Image processing and alt-text generation
- Content warning application
- Service distribution coordination

#### URL Processor (`muna.sh`)
- Standalone URL deobfuscation utility
- Follows redirect chains
- Removes tracking parameters
- Handles common URL shorteners
- Can be used independently of agaetr

### Service Architecture

#### Service Interface Standards
All output services follow a common interface pattern:

```bash
#!/bin/bash
# Service script checks if it's being sourced
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    # Direct execution - show help or run tests
    echo "This script is meant to be sourced"
    exit 1
fi

# Main service function
servicename_send() {
    # Access standard variables:
    # $title - Article title
    # $description - Main description
    # $description2 - Additional description (often archive links)
    # $hashtags - Associated hashtags
    # $link - Original article URL
    # $imgurl - Associated image URL
    # $ALT_TEXT - Alt text for image
    # $shortlink - Shortened URL (if shortening enabled)
    
    # Service-specific posting logic here
}
```

#### Service Categories

**Social Media Services**:
- `bluesky.sh` - Bluesky AT Protocol posting
- `toot.sh` - Mastodon/fediverse posting
- `pixelfed.sh` - Pixelfed image posting
- `tumblr.sh` - Tumblr posting

**Bookmarking Services**:
- `shaarli.sh` - Shaarli bookmark manager
- `wallabag.sh` - Wallabag read-later service

**Archive Services**:
- `wayback.sh` - Internet Archive submission
- `*_capture.sh` - Local screenshot/PDF capture
- `save_html.sh` - Local HTML archiving

**Communication Services**:
- `email.sh` - Email notifications
- `rss_gen.sh` - RSS feed generation

**Content Management**:
- `daily_posts.sh` - Daily digest creation

#### Service Variable Interface

Services receive these standardized variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `$title` | Article title | "New Technology Breakthrough" |
| `$description` | Main article description | "Scientists discover new method..." |
| `$description2` | Additional description | "Archived: https://web.archive.org/..." |
| `$hashtags` | Space-separated hashtags | "technology science research" |
| `$link` | Original article URL | "https://example.com/article" |
| `$imgurl` | Associated image URL | "https://example.com/image.jpg" |
| `$ALT_TEXT` | Image alt-text | "Photo of laboratory equipment" |
| `$shortlink` | Shortened URL | "https://short.ly/abc123" |

### Content Warning System

#### Multi-Level Filtering
Content warnings are applied through multiple levels:

1. **Global Filters**: Keywords that always trigger warnings across all feeds
2. **Feed-Specific Settings**: Per-feed content warning configuration
3. **Advanced Keyword Groups**: Custom categorized warning systems

#### Content Warning Processing Flow

```
Article Content → Keyword Matching → Category Assignment → Warning Generation
       ↓
   Text Analysis (title, description, tags)
       ↓
   Filter Application (global, feed-specific, advanced)
       ↓
   Warning Composition (multiple categories combined)
       ↓
   Service Distribution (with appropriate warnings)
```

#### Warning Application Logic
- Content warnings automatically mark images as sensitive
- Multiple warning categories are combined intelligently
- Service-specific formatting is applied during distribution
- Warnings can be configured as global, appended, replaced, or ignored

### Configuration Architecture

#### Hierarchical Configuration
Configuration follows a hierarchical structure:

1. **Default Settings**: System-wide defaults in `[DEFAULT]` section
2. **Feed-Specific Settings**: Individual feed configurations override defaults
3. **Service Settings**: Service-specific authentication and options
4. **Advanced Rules**: Content warning and processing rules

#### Configuration File Structure
```ini
[DEFAULT]                    # Global defaults
# Basic settings, filters, service paths

[Feed1], [Feed2], ...       # Individual feed configurations
# Feed-specific overrides

[CW1], [CW2], ...          # Content warning rules
# Advanced keyword matching
```

#### XDG Directory Compliance
agaetr follows XDG Base Directory specification:
- **Configuration**: `$XDG_CONFIG_HOME/agaetr/` (usually `~/.config/agaetr/`)
- **Data**: `$XDG_DATA_HOME/agaetr/` (usually `~/.local/share/agaetr/`)
- **Runtime**: Uses temporary directories for processing

### Extension Points

#### Adding New Services

To add a new output service:

1. **Create service script** in `out_avail/newservice.sh`
2. **Implement service function** following the standard interface
3. **Add configuration options** to `agaetr.ini`
4. **Enable service** by symlinking to `out_enabled/`

Example template:
```bash
#!/bin/bash
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
    echo "This script is meant to be sourced"
    exit 1
fi

newservice_send() {
    # Check if service is configured
    if [[ -z "$NEWSERVICE_CONFIG" ]]; then
        echo "New service not configured"
        return 1
    fi
    
    # Apply service-specific character limits
    local post_text="$title - $description"
    if (( ${#post_text} > 280 )); then
        post_text="${post_text:0:277}..."
    fi
    
    # Call service API or command
    newservice-cli post "$post_text" --image "$imgurl" --alt "$ALT_TEXT"
}
```

#### Custom Preprocessing

Add custom preprocessing by:

1. **Writing preprocessing commands** (usually sed scripts)
2. **Configuring in feed sections** with `src`, `cmd`, `url` pattern
3. **Testing preprocessing** before enabling feeds

#### Content Warning Extension

Extend content warning system by:

1. **Adding new CW sections** to configuration
2. **Defining keyword groups** for specific topics
3. **Testing keyword matching** with sample content
