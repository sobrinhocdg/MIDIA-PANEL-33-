# 🎬 MIDIA PANEL 33 [ULTIMATE EDITION]

A powerful terminal-based media center that brings together YouTube, anime streaming, music playback, and torrent-based movie/series watching in a beautiful, interactive CLI interface.

## ✨ Features

- **🎥 YouTube Video Search & Playback** - Search and watch YouTube videos directly from your terminal
- **⚔️ Anime Streaming** - Integrated with `ani-cli` for anime discovery and playback
- **🎵 Music Player** - Audio-only YouTube playback for music listening
- **🍿 Movies & Series** - Stream movies and TV shows via Stremio metadata and Torrentio magnets
- **🎨 Beautiful UI** - Modern terminal interface powered by `gum` with styled components
- **⚡ Dependency Checking** - Automatic validation of required tools on startup

## 📋 Prerequisites

Before running the script, ensure you have the following dependencies installed:

| Tool | Description |
|------|-------------|
| `gum` | Modern shell utility for styled prompts |
| `ytfzf` | YouTube search and playback for terminal |
| `ani-cli` | CLI tool for streaming anime |
| `curl` | HTTP client for API requests |
| `jq` | JSON processor for parsing API responses |
| `mpv` | Media player for video/audio playback |

### Installation (Ubuntu/Debian)

```bash
# Install system packages
sudo apt update && sudo apt install -y curl jq mpv

# Install gum
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://repo.charm.sh/apt/gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/charm.gpg
echo "deb [signed-by=/etc/apt/keyrings/charm.gpg] https://repo.charm.sh/apt/ * *" | sudo tee /etc/apt/sources.list.d/charm.list
sudo apt update && sudo apt install -y gum

# Install ytfzf (requires git)
git clone https://github.com/pystardust/ytfzf.git ~/.local/share/ytfzf
cd ~/.local/share/ytfzf
sudo make install install-extras

# Install ani-cli
sudo curl -L https://raw.githubusercontent.com/pystardust/ani-cli/master/ani-cli -o /usr/local/bin/ani-cli
sudo chmod +x /usr/local/bin/ani-cli
```

### Installation (Arch Linux)

```bash
# Using yay or paru
yay -S gum ytfzf ani-cli curl jq mpv
```

### Installation (macOS)

```bash
# Using Homebrew
brew install gum curl jq mpv

# Install ytfzf
git clone https://github.com/pystardust/ytfzf.git ~/.local/share/ytfzf
cd ~/.local/share/ytfzf
make install install-extras

# Install ani-cli
curl -L https://raw.githubusercontent.com/pystardust/ani-cli/master/ani-cli -o /usr/local/bin/ani-cli
chmod +x /usr/local/bin/ani-cli
```

## 🚀 Usage

1. **Clone or download the script:**

```bash
git clone <repository-url>
cd MIDIA-PANEL-33-
```

2. **Make it executable:**

```bash
chmod +x midia-panel.sh
```

3. **Run the panel:**

```bash
./midia-panel.sh
```

## 🎯 Modules Overview

### 1. YouTube (Video)
Search for any video by title and play it directly using `ytfzf`. Supports quality selection and various playback options.

### 2. Animes (ani-cli)
Launches the full `ani-cli` interface for browsing, searching, and streaming anime content with subtitle support.

### 3. Music (Audio Only)
Search for songs and play them in audio-only mode, perfect for background music while working in the terminal.

### 4. Movies & Series (Torrentio + MPV)
Advanced module that:
- Queries Stremio's Cinemeta API for accurate metadata
- Supports both movies and TV series
- For series: allows season and episode selection
- Fetches available torrents via Torrentio
- Displays resolution options with seed information
- Streams via magnet links using MPV

> ⚠️ **Note:** This module uses P2P technology. Ensure you comply with your local copyright laws and consider using a VPN for privacy.

## 🛠️ Configuration

The script includes the following customizable settings at the top of the file:

- **PATH**: Extends PATH to include `~/.local/bin` and pnpm directories
- **Color Scheme**: Configurable foreground colors for different UI elements
  - Primary: Cyan (87)
  - Secondary: Pink (212)
  - Dim: Gray (240)
  - Error: Red (196)
  - Success: Green (118)

## 📁 Project Structure

```
MIDIA-PANEL-33-/
├── midia-panel.sh    # Main script
├── README.md         # This documentation
└── LICENSE           # MIT License
```

## 🔒 Security & Privacy

- No data is stored or transmitted to third-party servers beyond API queries
- Torrent streaming uses direct magnet links without intermediary tracking
- All API calls are made directly from your machine to public endpoints
- Temporary files are cleaned up automatically on exit

## 🐛 Troubleshooting

### Common Issues

**"Command not found" errors:**
- Ensure all dependencies are installed and in your PATH
- Run `./midia-panel.sh` with bash explicitly: `bash midia-panel.sh`

**No torrents found for movies/series:**
- Try alternative titles or English names
- Some content may not be available via public torrents
- Check your internet connection

**MPV playback issues:**
- Verify mpv is correctly installed: `mpv --version`
- Some formats may require additional codecs

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.

## 🙏 Acknowledgments

- [gum](https://github.com/charmbracelet/gum) - For the beautiful TUI components
- [ytfzf](https://github.com/pystardust/ytfzf) - YouTube terminal interface
- [ani-cli](https://github.com/pystardust/ani-cli) - Anime streaming CLI
- [Stremio](https://stremio.com/) - Metadata API
- [Torrentio](https://torrentio.strem.fun/) - Torrent aggregation service
- [mpv](https://mpv.io/) - Media player

---

**Made with ❤️ for terminal enthusiasts**

*Version: Ultimate Edition | Last Updated: 2025*