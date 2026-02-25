---
name: unsplash
description: "Search and download high-quality free images from Unsplash. Use when the user asks for stock photos, background images, blog images, wallpaper, or any high-quality images. Supports searching by keyword, orientation filtering (landscape/portrait/squarish), random photos, and direct download. NO API key required."
homepage: https://unsplash.com
metadata:
  { "openclaw": { "emoji": "📷", "requires": { "bins": ["python3"] } } }
---

# Unsplash Image Search

Get millions of high-resolution, royalty-free images from Unsplash — no API key required.

## When to Use

✅ **USE this skill when:**

- "Find me a background image for..."
- "Search for stock photos of..."
- "I need a wallpaper..."
- "Get me a random nature photo"
- "Download an image from Unsplash"

## When NOT to Use

❌ **DON'T use this skill when:**

- You need images from other stock sites (Shutterstock, Getty, etc.)
- You need to upload images to Unsplash
- You need advanced search filters (color, collection, etc.)

## Commands

### Search Images

```bash
# Basic search
unsplash_search.py search "mountain" --count 5

# With orientation filter
unsplash_search.py search "office" --orientation landscape --count 10

# With size
unsplash_search.py search "cat" --size full --count 3
```

### Random Image

```bash
# Random image
unsplash_search.py random

# Random with topic
unsplash_search.py random --query "nature"

# Random with orientation
unsplash_search.py random --query "city" --orientation portrait
```

### Download Image

```bash
# Download to default filename
unsplash_search.py download "https://source.unsplash.com/..."

# Download with custom filename
unsplash_search.py download "https://source.unsplash.com/..." --output wallpaper.jpg
```

## Options

| Option | Short | Values | Description |
|--------|-------|--------|-------------|
| `--count` | `-c` | 1-100 | Number of URLs to generate (default: 10) |
| `--orientation` | `-o` | landscape, portrait, squarish | Filter by orientation |
| `--size` | `-s` | thumb, small, regular, full | Image size (default: regular) |
| `--resolve` | `-r` | - | Resolve to final image URLs (slower) |
| `--json` | `-j` | - | Output as JSON |
| `--output` | `-o` | filename | Output filename for download |

## Image Sizes

| Size | Dimensions | Use Case |
|------|------------|----------|
| `thumb` | 200x200 | Thumbnails, previews |
| `small` | 400x300 | Small previews |
| `regular` | 1080x720 | Web display (default) |
| `full` | 1920x1080 | HD backgrounds, wallpapers |

## Examples

### Find Blog Background

```bash
unsplash_search.py search "dark abstract" --orientation landscape --size full --count 5
```

### Random Wallpaper

```bash
unsplash_search.py random --query "nature landscape" --size full
```

### JSON Output for Automation

```bash
unsplash_search.py search "coffee" --json
```

## Notes

- No API key needed (uses Unsplash Source API)
- Images are royalty-free for commercial and personal use
- Attribution appreciated but not required
- Each URL with different `sig` parameter returns different image
