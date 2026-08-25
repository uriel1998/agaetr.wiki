# Muna and Other Utility Programs

This document covers the utility programs that support agaetr's core functionality, including URL processing, content enhancement, and automated posting helpers.

## Overview

agaetr includes several utility programs that handle specialized tasks:

- **muna.sh** - URL deobfuscation and redirect resolution
- **ai_gen_alt_text.sh** - AI-powered image alt-text generation
- **ai_gen_summary_text.sh** - AI-powered content summarization
- **send_daily_posts.sh** - Daily post email compilation
- **send_daily_posts_wordpress.sh** - WordPress-specific daily posts
- **gotumblr_ss.go** - Tumblr posting utility (Go implementation)

These utilities extend agaetr's capabilities and can often be used independently for other projects.

## muna.sh - URL Deobfuscation

muna (meaning "remember" in Old English) is a URL deobfuscation and redirect-following utility that cleans up URLs before processing.

### Purpose

muna solves common URL problems:
- Removes tracking parameters
- Follows redirect chains to final destinations
- Expands shortened URLs
- Cleans up marketing wrapper URLs
- Provides consistent URL formatting
- Keeps the original URL when it cannot safely determine a better destination

### Features

- **Redirect Following**: Follows HTTP redirects to final destination
- **Parameter Cleaning**: Removes known tracking parameters
- **Shortener Expansion**: Expands URLs from common shortening services
- **Error Handling**: Graceful handling of broken or inaccessible URLs
- **Standalone Usage**: Can be used independently of agaetr
 
### Usage

#### Command Line
```bash
./muna.sh "https://shortened.url/abc123"
./muna.sh "https://example.com/article?utm_source=twitter&utm_campaign=spam"
```

#### Within agaetr
muna is automatically called during the push phase to clean URLs before posting.

If a probe fails or the Internet Archive has no capture, agaetr now keeps the original URL rather than blanking the link field.

#### Integration with Other Tools
```bash
# Use in scripts
CLEAN_URL=$(./muna.sh "$DIRTY_URL")
echo "Cleaned URL: $CLEAN_URL"

# Pipe processing
echo "https://bit.ly/example" | ./muna.sh
```

### Example Transformations

```
Input:  https://bit.ly/3xyz123
Output: https://example.com/the-actual-article

Input:  https://example.com/article?utm_source=newsletter&utm_campaign=weekly
Output: https://example.com/article

Input:  https://t.co/AbCdEfGhIj
Output: https://news-site.com/breaking-news-story
```

## AI-Powered Content Enhancement

### ai_gen_alt_text.sh - Image Alt-Text Generation

Generates descriptive alt-text for images using OpenAI's vision API.

#### Purpose
- Improves accessibility by providing alt-text for images
- Enhances social media posts with descriptive image information
- Reduces manual effort in content curation
- Supports screen readers and accessibility tools

#### Requirements
- OpenAI API key in environment variable `OPENAI_API_KEY`
- curl for API communication
- Internet connectivity

#### Setup
```bash
export OPENAI_API_KEY="your-openai-api-key-here"
```

#### Usage
```bash
# Generate alt-text for an image URL
./ai_gen_alt_text.sh "https://example.com/image.jpg"

# Output example:
"A photograph of a modern laboratory with scientific equipment, including microscopes and computer workstations, with researchers in white lab coats working at various stations."
```

#### Integration
The script is automatically called by agaetr when:
- Processing articles with images
- No existing alt-text is available
- The OpenAI API key is configured


### ai_gen_summary_text.sh - Content Summarization

Generates concise summaries of article content using AI.

#### Purpose
- Creates brief summaries for long articles
- Enhances social media posts with key points
- Provides consistent summary formatting
- Reduces character count for platform limits

#### Requirements
- OpenAI API key in environment variable `OPENAI_API_KEY`
- Article text or URL input
- curl for API communication

#### Usage
```bash
# Summarize from URL
./ai_gen_summary_text.sh "https://example.com/long-article"

# Summarize from text file
./ai_gen_summary_text.sh < article.txt

# Pipe content
curl -s "https://example.com/article" | ./ai_gen_summary_text.sh
```

#### Output Example
```
Original: [3000-word article about quantum computing]
Summary: "Researchers have developed a new quantum computing architecture that could solve optimization problems 1000x faster than classical computers. The breakthrough uses error-corrected qubits and novel algorithms to maintain quantum coherence longer than previous systems."
```
 

## Daily Post Compilation Tools

### send_daily_posts.sh - Email Daily Digest

Compiles and emails daily post summaries.

#### Purpose
- Creates daily digest emails of shared content
- Provides backup record of posted items
- Enables sharing with team members or family
- Supports multiple output formats
- Uses existing `sendmail` implementation on the host system

#### Configuration
Configure in `agaetr.ini`:
```ini
daily_email_to = recipient1@example.com,recipient2@example.com
daily_email_from = your-agaetr@example.com
```

#### Usage
```bash
# Send today's digest
./send_daily_posts.sh
 
```
 

### send_daily_posts_wordpress.sh - WordPress Integration

Specialized daily post compiler for WordPress blogs using the Postie email-to-post plugin.

#### Purpose
- Creates WordPress-compatible daily post content
- Formats posts with proper WordPress markup
- Enables automated blog posting

#### Configuration
```ini
daily_blog_email_to=postie_email_to_send_to@example.com
daily_blog_email_from=your-email@example.com
```


#### Usage
```bash
# Create and post today's digest to WordPress
./send_daily_posts_wordpress.sh

```

## Tumblr Integration

### gotumblr_ss.go - Tumblr Posting Utility

Go-based utility for posting to Tumblr. Depreciated in favor of the [Python implementation](https://github.com/uriel1998/python_tumblr_poster).

Here for historical purposes.
