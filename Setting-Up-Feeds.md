# Setting Up Feeds

This guide covers how to configure RSS feeds in agaetr, including basic feed configuration, preprocessing options, content warnings, and advanced filtering systems.


## Overview

Feed information is configured in `$HOME/.config/agaetr/agaetr.ini`. Each feed is defined in its own section with a unique identifier, starting from `[Feed1]` and incrementing for each additional feed.

## Basic Feed Configuration

### Simple Feed Setup

The most basic feed configuration requires only a URL:

```ini
[Feed1]
url = https://example.com/rss.xml
```

### Complete Feed Configuration

A fully configured feed might look like:

```ini
[Feed2]
url = https://ideatrash.net/feed
sensitive = yes
ContentWarning = yes
GlobalCW = ideatrash
```

## Overview

Feed information is configured in `$HOME/.config/agaetr/agaetr.ini`. Each feed is defined in its own section with a unique identifier, starting from `[Feed1]` and incrementing for each additional feed.

## Basic Feed Configuration

### Simple Feed Setup

The most basic feed configuration requires only a URL:

```ini
[Feed1]
url = https://example.com/rss.xml
```

### Complete Feed Configuration

A fully configured feed might look like:

```ini
[Feed2]
url = https://ideatrash.net/feed
sensitive = yes
ContentWarning = yes
GlobalCW = ideatrash
```

### Shaarli-Specific Configuration

For Shaarli feeds:
1. Enable "RSS direct links" in Shaarli preferences
2. This ensures links point to the actual content, not your Shaarli instance
3. Use the direct RSS feed URL from your Shaarli installation


## Content Warning System

agaetr includes a content warning system that can automatically flag sensitive content based on keywords.

### Basic Content Warnings

Content warnings are triggered by:
1. **Global filters**: Keywords in the `filters` setting that apply to all feeds
2. **Feed-specific settings**: Individual feed configurations
3. **Advanced keyword matching**: Custom keyword groups (see below)

### Content Warning Behavior

When content warnings are triggered:
- Posts are marked with appropriate content warning text
- Images are automatically marked as sensitive
- Multiple warning keywords are combined appropriately

### Feed-Specific Content Warning Examples

**Feed with no content warnings**:
```ini
[Feed1]
url = /feeds/safe_content.xml
sensitive = yes
ContentWarning = no
GlobalCW = 
```

**Feed with global content warning**:
```ini
[Feed2]
url = https://news-site.com/feed
sensitive = yes
ContentWarning = yes
GlobalCW = news
```

**Feed with conditional content warnings**:
```ini
[Feed3]
url = https://mixed-content.com/feed
sensitive = no
ContentWarning = yes
GlobalCW = 
```
In this case, images are only marked sensitive when content warnings are triggered by filter keywords.

## Advanced Content Warning System

The advanced system allows you to create custom keyword groups that trigger specific content warning labels.

### Advanced Content Warning Configuration

Define keyword groups in numbered sections:

```ini
[CW1]
keyword = discrimination
matches = ableism ageism bigot classism diversity homophobia racism sexism transphobia nazi supremacist

[CW2]
keyword = uspol
matches = trump politics judge climate congress senate policy government gop democrat impeachment

[CW3]
keyword = violence
matches = gun death murder rape suicide terrorism violence weapons war torture
```

### Advanced Content Warning Rules

- **keyword**: The content warning label that appears in posts
- **matches**: Space-separated words that trigger this content warning
- **Word matching**: Matches whole words, so "war" won't match "software" or "warframe"
- **Partial matching**: "abuse" will match "child abuse" and "sexual abuse"
- **Case insensitive**: Matching is not case-sensitive


### Content Warning Best Practices

1. **Use descriptive keywords**: Make content warnings informative but not triggering themselves
2. **Avoid sensitive words in keywords**: Don't use potentially harmful words as the keyword label
3. **Group related concepts**: Combine similar topics under broader categories
4. **Test your filters**: Use a few test feeds to verify your content warning system works as expected
5. **Review periodically**: Update your keyword lists as new topics emerge

### Sample Content Warning File

agaetr includes a sample content warning list in `cwlist.txt` for reference. You can use this as a starting point for your own content warning system.

