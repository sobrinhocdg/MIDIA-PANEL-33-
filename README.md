# Midia Panel 33

A streamlined terminal interface for managing and streaming media. This script unifies YouTube, Anime, Music, and Torrent streaming into a single, cohesive menu driven by `gum` for a modern TUI experience.

## Features

- **YouTube**: Search and stream videos directly in the terminal.
- **Anime**: Integrated `ani-cli` support for browsing and playing anime.
- **Music**: Audio-only mode for YouTube streams (background play).
- **Movies & Series**: Fetch metadata via Stremio/Cinemeta and stream torrents via Torrentio using `mpv`.
- **Dependency Check**: Automatically validates required tools before launching.

## Prerequisites

This tool acts as a wrapper for several powerful CLI utilities. You must have the following installed:

| Tool | Description |
|------|-------------|
| `gum` | Modern shell utility for styled prompts |
| `ytfzf` | YouTube search and playback for terminal |
| `ani-cli` | CLI tool for browsing and streaming anime |
| `curl` | HTTP client for API requests |
| `jq` | JSON processor for parsing API responses |
| `mpv` | Media player for video/audio playback |

### Installation

#### Debian/Ubuntu
```bash
sudo apt update
sudo apt install curl jq mpv git golang-go

# Install gum
go install github.com/charmbracelet/gum@latest

# Install ytfzf
git clone https://github.com/pystardust/ytfzf.git
cd ytfzf && sudo make install
cd .. && rm -rf ytfzf

# Install ani-cli
git clone https://github.com/pystardust/ani-cli.git
cd ani-cli && sudo make install
cd .. && rm -rf ani-cli
```

#### Arch Linux
```bash
sudo pacman -Syu curl jq mpv go git
go install github.com/charmbracelet/gum@latest
# Install ytfzf and ani-cli from AUR
yay -S ytfzf ani-cli
```

#### macOS
```bash
brew install curl jq mpv go git yt-dlp
go install github.com/charmbracelet/gum@latest
# ytfzf and ani-cli may require manual installation
```

> **Note**: Ensure `~/.local/bin` is in your `$PATH` if you installed `gum` via Go.

## Usage

1. Make the script executable:
   ```bash
   chmod +x midia-panel.sh
   ```

2. Run the script:
   ```bash
   ./midia-panel.sh
   ```

3. Navigate the menu to choose between YouTube, Anime, Music, or Movies/Series.

## How It Works

- **Cinema Module**: Queries the Stremio Cinemeta API to resolve titles to IMDB IDs, then fetches available streams from Torrentio. Selected streams are played directly in `mpv` via magnet links.
- **Safety**: Temporary files are used for processing and cleaned up automatically on exit.

## Configuration

If your tools are installed in non-standard locations, adjust the `PATH` variable at the top of the script:

```bash
export PATH="$HOME/.local/bin:/usr/local/bin:/usr/bin:/bin:$PATH"
```

## Legal & Disclaimer

- This tool aggregates links from public APIs and third-party services.
- Streaming copyrighted content via torrents may be illegal in your jurisdiction.
- The authors are not responsible for how this tool is used. Comply with local laws and terms of service.
- Using a VPN is recommended when utilizing torrent features.

## License

MIT License. Feel free to modify and distribute.
