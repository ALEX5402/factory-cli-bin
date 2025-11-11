# factory-cli-bin

Arch Linux package for Factory CLI - an AI-powered terminal assistant that installs the `droid` command.

## Description

Factory CLI is an intelligent terminal assistant that helps you interact with your system using natural language. This package provides a prebuilt binary distribution of the `droid` command for Arch Linux.

## Features

- 🚀 **Automatic version detection** - Always installs the latest version from Factory's release server
- 🎯 **CPU optimization** - Automatically detects AVX2 support and installs optimized binaries for x86_64
- 🔒 **Checksum verification** - Verifies integrity of downloaded binaries
- 📦 **Bundled ripgrep** - Includes ripgrep binary optimized for Factory CLI
- 🏗️ **Multi-architecture** - Supports both x86_64 and aarch64 (ARM64)

## Installation

### From AUR

```bash
# Using yay
yay -S factory-cli-bin

# Using paru
paru -S factory-cli-bin

# Using makepkg
git clone https://aur.archlinux.org/factory-cli-bin.git
cd factory-cli-bin
makepkg -si
```

### Manual Installation

```bash
# Clone this repository
git clone <repository-url>
cd factory-cli-bin

# Build and install
makepkg -si
```

## Usage

After installation, simply run:

```bash
droid
```

This will start an interactive session with Factory CLI.

For more information on using Factory CLI, visit the [official documentation](https://factory.ai).

## Package Details

- **Package name:** `factory-cli-bin`
- **Binary name:** `droid`
- **Installation location:** `/usr/bin/droid`
- **Library location:** `/usr/lib/factory/`
- **Dependencies:** `curl`
- **Optional dependencies:** `ripgrep` (system ripgrep can be used instead of bundled version)

## Architecture Support

- **x86_64** - Intel/AMD 64-bit processors
  - Automatic AVX2 detection for optimized builds
  - Falls back to baseline build if AVX2 is not available
- **aarch64** - ARM 64-bit processors (e.g., Apple Silicon, Raspberry Pi)

## How It Works

1. The PKGBUILD automatically fetches the latest version from Factory's install script
2. Based on your CPU architecture and features (AVX2), it downloads the appropriate binary
3. Checksums are verified for both the `droid` binary and bundled `ripgrep`
4. A wrapper script ensures the bundled `ripgrep` is used only for Factory CLI

## File Structure

```
factory-cli-bin/
├── PKGBUILD                    # Main build script
├── factory-cli-bin.install     # Post-install hooks
├── .SRCINFO                    # AUR metadata
└── README.md                   # This file
```

## Building from Source

The package doesn't build from source but downloads prebuilt binaries. To update the version:

```bash
# Update version detection
makepkg -od

# Regenerate .SRCINFO
makepkg --printsrcinfo > .SRCINFO

# Build package
makepkg -si
```

## Configuration

Factory CLI stores its configuration in `~/.factory/` (if applicable). This directory is preserved when the package is removed.

## Troubleshooting

### Command not found after installation

Make sure `/usr/bin` is in your PATH:

```bash
echo $PATH | grep -q /usr/bin && echo "OK" || echo "Add /usr/bin to PATH"
```

### Checksum verification failed

This usually means:
1. The download was corrupted - try again
2. Factory has released a new version - update the package

```bash
makepkg -od  # Update version
makepkg -si  # Rebuild
```

### Binary shows Bun help text

This is expected when running `droid` without proper initialization. Try:

```bash
droid --version
droid --help
```

If you continue to see Bun help, the binary may be corrupted. Reinstall:

```bash
sudo pacman -R factory-cli-bin
yay -S factory-cli-bin
```

## Uninstallation

```bash
sudo pacman -R factory-cli-bin
```

Note: User configuration in `~/.factory/` is preserved. Remove manually if needed:

```bash
rm -rf ~/.factory
```

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

### Updating the Package

1. The `pkgver()` function automatically detects new versions
2. Update `pkgrel` if you make changes to the PKGBUILD
3. Regenerate `.SRCINFO` with `makepkg --printsrcinfo > .SRCINFO`
4. Submit changes

## License

Factory CLI's license can be found at [factory.ai](https://factory.ai). This PKGBUILD is provided as-is for packaging purposes.

## Links

- **Official website:** https://factory.ai
- **Install script:** https://app.factory.ai/cli
- **AUR package:** https://aur.archlinux.org/packages/factory-cli-bin

## Maintainer

 - alex5402 <alexbhai@duck.com>

## Acknowledgments

- Factory.ai team for creating Factory CLI
- Arch Linux community for packaging standards
- Bundled ripgrep by BurntSushi

---

**Note:** This is an unofficial community package. For official support, please visit [factory.ai](https://factory.ai).
