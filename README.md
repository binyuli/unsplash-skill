# Unsplash Skill for OpenClaw

> Search and download high-quality free images from Unsplash — no API key required.

## What is this?

This is an [OpenClaw](https://github.com/openclaw/openclaw) skill that lets you search and download millions of high-resolution, royalty-free images from [Unsplash](https://unsplash.com) directly from your OpenClaw assistant.

## Features

- 🔍 **Search images** by keyword
- 📐 **Filter by orientation** — landscape, portrait, squarish
- 📏 **Multiple sizes** — thumbnail to full HD
- 🎲 **Random photos** — get surprise images
- ⬇️ **Direct download** — save images locally
- 🔑 **No API key required** — uses public Unsplash Source API

## Installation

### Option 1: Clone to your skills directory

```bash
cd ~/.openclaw/skills
git clone https://github.com/binyuli/unsplash-skill.git unsplash
```

### Option 2: Manual install

1. Create the skill directory:
   ```bash
   mkdir -p ~/.openclaw/skills/unsplash/scripts
   ```

2. Download the files:
   ```bash
   # Download SKILL.md
   curl -o ~/.openclaw/skills/unsplash/SKILL.md \
     https://raw.githubusercontent.com/binyuli/unsplash-skill/main/SKILL.md

   # Download script
   curl -o ~/.openclaw/skills/unsplash/scripts/unsplash_search.py \
     https://raw.githubusercontent.com/binyuli/unsplash-skill/main/scripts/unsplash_search.py

   # Make executable
   chmod +x ~/.openclaw/skills/unsplash/scripts/unsplash_search.py
   ```

3. Restart OpenClaw or reload skills.

## Usage

Once installed, you can ask your OpenClaw assistant:

- "Find me 5 landscape images of mountains"
- "Get me a random nature wallpaper"
- "Search for coffee shop photos"
- "Download this image: [url]"

## Command Line

You can also use the script directly:

```bash
# Search for images
python3 ~/.openclaw/skills/unsplash/scripts/unsplash_search.py search "sunset" --count 5

# Get a random photo
python3 ~/.openclaw/skills/unsplash/scripts/unsplash_search.py random --query "nature"

# Download an image
python3 ~/.openclaw/skills/unsplash/scripts/unsplash_search.py download "https://source.unsplash.com/..." --output photo.jpg
```

### Available Commands

| Command | Description |
|---------|-------------|
| `search <query>` | Search for images by keyword |
| `random` | Get a random image URL |
| `download <url>` | Download an image to local file |

### Options

| Option | Short | Description |
|--------|-------|-------------|
| `--count` | `-c` | Number of URLs to generate (default: 10) |
| `--orientation` | `-o` | Filter: landscape, portrait, squarish |
| `--size` | `-s` | Size: thumb, small, regular, full |
| `--json` | `-j` | Output as JSON |
| `--output` | `-o` | Output filename for download |

## Image Sizes

| Size | Dimensions | Best For |
|------|------------|----------|
| `thumb` | 200x200 | Thumbnails |
| `small` | 400x300 | Previews |
| `regular` | 1080x720 | Web display (default) |
| `full` | 1920x1080 | Wallpapers, HD backgrounds |

## Examples

### Find blog background

```bash
unsplash_search.py search "dark abstract" --orientation landscape --size full --count 5
```

### Get random wallpaper

```bash
unsplash_search.py random --query "nature landscape" --size full
```

### JSON output for automation

```bash
unsplash_search.py search "coffee" --json
```

## Requirements

- Python 3.6+
- No additional dependencies (uses standard library only)

## License

Images from Unsplash are free to use for commercial and non-commercial purposes. See [Unsplash License](https://unsplash.com/license) for details.

This skill is provided as-is under the MIT License.

## Attribution

While not required, attribution to Unsplash is appreciated:

> Photo from [Unsplash](https://unsplash.com)

## Links

- [OpenClaw](https://github.com/openclaw/openclaw)
- [OpenClaw Docs](https://docs.openclaw.ai)
- [Unsplash](https://unsplash.com)
- [Unsplash Source API](https://source.unsplash.com)
