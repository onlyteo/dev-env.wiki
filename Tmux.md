🠈 **[Home](Home)**

Setup of the tmux terminal multiplexer and related config.

## Tmux Setup

### 1. Install Tmux
```shell
sudo apt install tmux
```

### 2. Install the Tmux Plugin Manager
```shell
mkdir -p ~/.config/tmux/plugins
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm
```

### 3. Add Tmux configuration file `~/.config/tmux/tmux.conf`
```shell
# Bind C-r to reload this config file
unbind r
bind r source-file ~/.config/tmux/tmux.conf \; display "Tmux config reloaded!"

unbind h
unbind v
bind h split-window -v
bind v split-window -h

# Toggle mouse support
bind m set -g mouse on \; display "Mouse: ON"
bind M set -g mouse off \; display "Mouse: OFF"

# Enable mouse support
set -g mouse on

# List of plugins
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-sensible'
set -g @plugin 'dracula/tmux'

# Dracula theme setup
set -g @dracula-plugins "cpu-usage ram-usage"

# Initialize Tmus Plugin Manager (keep this line at the very bottom of tmux.conf)
run '~/.config/tmux/plugins/tpm/tpm'
```

### 4. Install Tmux plugins with the following key combinations
```shell
Ctrl-b Shift-i
```

