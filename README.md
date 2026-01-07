# Wezterm-LazyVim-Tmux-and-Gemini-Cli-config

# Terminal Development Environment Setup

A guide to setting up a high-performance terminal workflow using WezTerm, Zsh, Starship, Tmux, and LazyVim.

## 1. Terminal Emulator (WezTerm)

Install WezTerm and create the configuration directory:

```bash
brew install --cask wezterm
mkdir -p ~/.config/wezterm/
vim ~/.config/wezterm/wezterm.lua
```

Add the following configuration to `wezterm.lua`:

```lua
local wezterm = require 'wezterm'
local config = wezterm.config_builder()

config.colors = {
  foreground = '#ffffff',
  background = '#000000',
  cursor_bg = '#ffffff',
  cursor_fg = '#000000',
  ansi = {
    '#000000', '#ff5555', '#50fa7b', '#f1fa8c', '#bd93f9', '#ff79c6', '#8be9fd', '#bbbbbb',
  },
  brights = {
    '#555555', '#ff5555', '#50fa7b', '#f1fa8c', '#bd93f9', '#ff79c6', '#8be9fd', '#ffffff',
  },
}

config.enable_tab_bar = false
config.window_background_opacity = 1.0
config.window_decorations = "RESIZE"
config.window_padding = { left = 5, right = 5, top = 20, bottom = 20 }
config.font_size = 15.0
config.font = wezterm.font 'JetBrains Mono'

return config;
```

## 2. Shell Setup (Zsh)

Install syntax highlighting and autosuggestions:

```bash
brew install zsh-autosuggestions zsh-syntax-highlighting
```

Open your Zsh configuration:

```bash
vim ~/.zshrc
```

Add these lines (typically at the top of the file):

```bash
source $HOMEBREW_PREFIX/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
source $HOMEBREW_PREFIX/share/zsh-autosuggestions/zsh-autosuggestions.zsh
```

Apply changes by restarting the shell:

```bash
exec zsh
```

## 3. Prompt (Starship)

Install Starship and create the config file:

```bash
brew install starship
mkdir -p ~/.config/
vim ~/.config/starship.toml
```

Paste the following configuration:

```toml
format = """
$directory\
$git_branch\
$git_status\
$golang\
$nodejs\
$rust\
$docker_context\
$kubernetes\
$cmd_duration\
$line_break\
$character"""

[directory]
style = "bold cyan"
truncation_length = 3
truncation_symbol = "…/"
read_only = " 🔒"

[git_branch]
symbol = " "
style = "bold purple"

[git_status]
style = "bold red"
format = '([$all_status$ahead_behind]($style) )'

[golang]
symbol = " "
style = "bold blue"

[nodejs]
symbol = " "
style = "bold green"

[rust]
symbol = " "
style = "bold red"

[docker_context]
symbol = " "
style = "bold blue"

[kubernetes]
symbol = "☸ "
style = "bold blue"
format = '[$symbol$context( \($namespace\))]($style) '

[cmd_duration]
min_time = 2000
format = "[$duration]($style) "
style = "bold yellow"

[line_break]
disabled = false

[character]
success_symbol = "[➜](bold green)"
error_symbol = "[✗](bold red)"
```

To activate Starship, add this line to the end of your `~/.zshrc`:

```bash
eval "$(starship init zsh)"
```

Reload configuration:

```bash
source ~/.zshrc
```

## 4. Modern CLI Tools (Eza & Zoxide)

Replace standard `ls` and `cd` with modern alternatives for better performance and visuals.

```bash
brew install eza zoxide
vim ~/.zshrc
```

Add the initialization logic and aliases to your `.zshrc`. This also sets a high-contrast theme for `eza`:

```bash
eval "$(zoxide init zsh)"
alias cd="z"
alias ls="eza --icons --group-directories-first"
alias ll="eza -l --icons --group-directories-first --git"
alias la="eza -la --icons --group-directories-first --git"
alias lt="eza --tree --level=2 --icons"

export EZA_COLORS="reset:da=37:di=1;37:fi=37:ln=1;36:ex=1;32"
```

Reload configuration:

```bash
source ~/.zshrc
```

## 5. Tmux Setup

Install Tmux and the Plugin Manager (TPM):

```bash
brew install tmux
git clone [https://github.com/tmux-plugins/tpm](https://github.com/tmux-plugins/tpm) ~/.tmux/plugins/tpm
vim ~/.tmux.conf
```

Copy the following configuration:

```tmux
set -g default-terminal "tmux-256color"
set -ag terminal-overrides ",xterm-256color:RGB"

set -g mouse on

set -g base-index 1
set -g pane-base-index 1
set-window-option -g pane-base-index 1
set-option -g renumber-windows on

set -s escape-time 0

unbind C-b
set -g prefix C-a
bind C-a send-prefix

bind r source-file ~/.tmux.conf \; display "Config reloaded!"

bind | split-window -h -c "#{pane_current_path}"
bind - split-window -v -c "#{pane_current_path}"

bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R

bind -r H resize-pane -L 5
bind -r J resize-pane -D 5
bind -r K resize-pane -U 5
bind -r L resize-pane -R 5

set -g status-position bottom
set -g status-justify left
set -g status-style 'bg=default fg=white'

set -g status-left '#[fg=white,bold] #S #[fg=default] '
set -g status-left-length 20

set -g status-right ''

setw -g window-status-format '#[fg=gray]#I #W '
setw -g window-status-current-format '#[fg=white,bold]#I #W '

set -g pane-border-style 'fg=#333333'
set -g pane-active-border-style 'fg=white'

set -g message-style 'fg=white bg=default bold'

# Plugins
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-sensible'
set -g @plugin 'christoomey/vim-tmux-navigator'

run '~/.tmux/plugins/tpm/tpm'
```

Apply the configuration:

```bash
tmux source ~/.tmux.conf
```

## 6. LazyVim Setup

**Warning:** This will remove your existing Neovim configuration.

```bash
# Clean old config
rm -rf ~/.config/nvim
rm -rf ~/.local/share/nvim
rm -rf ~/.local/state/nvim
rm -rf ~/.cache/nvim

# Install Neovim
brew install neovim

# Clone LazyVim starter
git clone [https://github.com/LazyVim/starter](https://github.com/LazyVim/starter) ~/.config/nvim
rm -rf ~/.config/nvim/.git
```

Start Neovim to install plugins, then close it (`:q`):

```bash
nvim
```

### Configure Theme
Create the theme file: `vim ~/.config/nvim/lua/plugins/theme.lua`

```lua
return {
  {
    "folke/tokyonight.nvim",
    opts = {
      style = "night",
      transparent = true,
      styles = {
        sidebars = "transparent",
        floats = "transparent",
      },
      on_colors = function(colors)
        colors.bg = "#000000"
        colors.bg_dark = "#000000"
        colors.bg_float = "#000000"
      end,
    },
  },
}
```

### Enable Language Support
Edit the lazy config: `vim ~/.config/nvim/lua/config/lazy.lua`

Ensure your spec setup looks like this to enable Go, Rust, Docker, and others:

```lua
require("lazy").setup({
  spec = {
    { "LazyVim/LazyVim", import = "lazyvim.plugins" },
    
    -- Language & Tool Support
    { import = "lazyvim.plugins.extras.lang.go" },
    { import = "lazyvim.plugins.extras.lang.typescript" },
    { import = "lazyvim.plugins.extras.lang.rust" },
    { import = "lazyvim.plugins.extras.lang.docker" },
    { import = "lazyvim.plugins.extras.lang.json" },
    
    -- AI & Utils
    { import = "lazyvim.plugins.extras.coding.copilot" },
    { import = "lazyvim.plugins.extras.editor.harpoon2" },
    
    { import = "plugins" },
  },
})
```

## 7. Gemini CLI

Install the Google Gemini CLI tool globally:

```bash
npm install -g @google/gemini-cli
```

### Setup

1. Run the command:
   ```bash
   gemini
   ```
2. Login with your Google account.
3. Access settings:
   - Type `/settings` -> Feature enabled -> `true` -> Press `Esc`
   - Type `/model` -> Select `gemini 3.0` (or your preferred version)
4. Type your prompt to begin.

---

### Enjoy your new terminal workflow!
