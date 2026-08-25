# Usage Guide

## Command-Line Interface

agaetr is controlled through the main script `agaetr.sh` with various command-line options.

### Basic Syntax

```bash
./agaetr.sh [options]
```

### Available Options

#### Information and Help
- `--help`: Display help information and available options
- `--version`: Report the current version of agaetr
- `--locations`: Print configuration and data directory locations
- `--readme`: Display the README file on the console

#### Feed Operations
- `--pull`: Download and process configured RSS feeds
- `--push`: Send queued items to enabled output services
- `--loud`: Enable verbose logging. This can be placed before or after `--push`.

#### Single Item Operations
- `--url [URL]`: Add a single URL to the outbound queue
- `--description [text]`: Description text for single URL (use with --url)

#### Utility Operations
- `--muna [URL]`: Deobfuscate/unshorten a URL using the muna utility

### Usage Examples

#### Basic Operations

**Pull new items from all configured feeds**:
```bash
./agaetr.sh --pull
```

**Send all queued items to enabled services**:
```bash
./agaetr.sh --push
```

**Send queued items with verbose logging**:
```bash
./agaetr.sh --push --loud
```

**Pull and push in one command**:
```bash
./agaetr.sh --pull --push
```

#### Single Item Posting

**Add a single URL with description**:
```bash
./agaetr.sh --url "https://example.com/article" --description "Interesting article about technology"
```

**Add a URL without description** (title will be fetched automatically):
```bash
./agaetr.sh --url "https://example.com/article"
```
## Operation Workflow

### Normal Operation Cycle

1. **Pull Phase**: agaetr downloads RSS feeds and processes them
   - Fetches configured RSS feeds
   - Applies preprocessing if configured
   - Extracts article information
   - Checks for duplicates
   - Queues new items for posting

2. **Push Phase**: agaetr sends queued items to services
   - Processes oldest queued item first
   - Deobfuscates URLs using muna
   - Retrieves OpenGraph tags and images
   - Applies content warning rules
   - Sends to all enabled output services
   - Marks item as processed

If the queue is empty, `--push` now exits cleanly without rotating queue files.

### Data Flow

```
RSS Feeds → Pull → Processing → Queue → Push → Output Services
     ↓
 Preprocessing (if configured)
     ↓
 Content Analysis (CW, images)
     ↓
 Service Distribution
```


### Cron Job Best Practices

1. **Use full paths**: Always use absolute paths to the agaetr.sh script
2. **Environment variables**: Ensure the cron environment includes necessary variables
3. **User context**: Run cron jobs as the same user who configured the services
4. **Output handling**: Consider redirecting output to log files



## Interactive Tools

### Hooty - Interactive Posting

agaetr includes `hooty.sh`, an interactive tool for immediate posting:

```bash
./hooty.sh
```

Hooty provides:
- Interactive prompts for URL, title, and description
- Service selection interface
- Immediate posting to chosen services
- Integration with agaetr's service framework

See the [Hooty documentation](Hooty.md) for detailed usage.

### Bookmarker - Newsboat Integration

The bookmarker integrates with newsboat/newsbeuter for quick posting:

```bash
./bookmark.sh
```

Configure in newsboat's config:
```
bookmark-cmd "~/.newsboat/bookmark.sh"
bookmark-interactive yes
bookmark-autopilot no
```

See the [Bookmarker documentation](Bookmarker.md) for setup details.
