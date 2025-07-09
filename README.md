# Arch Linux Post-Install Script

A comprehensive, modular Bash post-installation script for Arch Linux using `yay` as the package manager.

## Features

- **Modular Design**: Tool definitions stored in a separate, editable `tools.sh` file
- **Tool Management**: Add, remove, and list tools with simple commands
- **Smart Installation**: Only installs enabled tools
- **Configuration Functions**: Automatic post-install configuration for supported tools
- **External Scripts**: Support for running external setup scripts
- **Utility Functions**: Helper functions like `append_if_missing` for safe file modifications
- **Comprehensive Logging**: All actions are logged for troubleshooting

## Prerequisites

- Arch Linux installation
- `yay` AUR helper installed
- `git` (for cloning this repository)

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/arch-post-install.git
   cd arch-post-install
   ```

2. Make the script executable:
   ```bash
   chmod +x arch-post-install.sh
   ```

3. Run the script:
   ```bash
   ./arch-post-install.sh
   ```

## Usage

### Install all enabled tools
```bash
./arch-post-install.sh
```

### List all available tools
```bash
./arch-post-install.sh list
```

### Add a new tool
```bash
# With default yay command
./arch-post-install.sh add tool_name

# With custom install command
./arch-post-install.sh add tool_name "custom install command"
```

### Remove a tool
```bash
./arch-post-install.sh remove tool_name
```

### Get tool suggestions
```bash
./arch-post-install.sh suggest
```

## Tool Configuration

Tools are defined in `tools.sh` with the following structure:

```bash
tools[tool_name]="enabled:true|command:yay -S tool_name|config:config_function|run_script:/path/to/script.sh"
```

Each tool can have:
- `enabled`: Whether to install this tool (true/false)
- `command`: Installation command (defaults to `yay -S`)
- `config`: Optional configuration function to run after installation
- `run_script`: Optional external script to execute

## Customization

### Adding a tool with configuration

1. Edit `tools.sh`
2. Add your tool definition:
   ```bash
   tools[my_tool]="enabled:true|command:yay -S my-tool|config:config_my_tool"
   ```

3. Add the configuration function:
   ```bash
   config_my_tool() {
       print_info "Configuring my_tool..."
       # Your configuration commands here
       append_if_missing "$HOME/.bashrc" "alias mt='my_tool'"
   }
   ```

### Using external scripts

1. Create your setup script
2. Reference it in the tool definition:
   ```bash
   tools[complex_tool]="enabled:true|command:yay -S complex-tool|run_script:./scripts/setup_complex_tool.sh"
   ```

## Included Tools

### Development Tools
- **git**: Version control system
- **neovim**: Modern vim-based editor
- **tmux**: Terminal multiplexer
- **zsh**: Z shell
- **oh-my-zsh**: Zsh configuration framework

### System Tools
- **htop**: Interactive process viewer
- **btop**: Resource monitor
- **neofetch**: System information tool
- **tree**: Directory tree viewer
- **bat**: Cat clone with syntax highlighting
- **exa**: Modern ls replacement
- **ripgrep**: Fast grep alternative
- **fzf**: Fuzzy finder

### Development Languages (disabled by default)
- **nodejs**: JavaScript runtime
- **python**: Python programming language
- **go**: Go programming language
- **rust**: Rust programming language
- **docker**: Container platform

### GUI Applications (disabled by default)
- **firefox**: Web browser
- **code**: Visual Studio Code
- **alacritty**: GPU-accelerated terminal

## Utility Functions

### append_if_missing
Safely append lines to configuration files:
```bash
append_if_missing "$HOME/.zshrc" "export EDITOR=nvim"
```

## Logging

All actions are logged to `~/.config/arch-post-install/install.log`

## Contributing

Feel free to submit issues and pull requests to improve this script.

## License

MIT License - See LICENSE file for details
