🠈 **[Home](Home)**

Setup an alternative terminal emulator.

Choose whatever terminal emulator you like, i.e.:
* Foot - [https://codeberg.org/dnkl/foot](https://codeberg.org/dnkl/foot)
* Ghostty - [https://ghostty.org](https://ghostty.org)
* Kitty - [https://sw.kovidgoyal.net/kitty](https://sw.kovidgoyal.net/kitty)
* Alacritty - [https://alacritty.org](https://alacritty.org)

## Setup Foot terminal
A fast, lightweight and minimalistic Wayland terminal emulator.

### Install Foot
```shell
# Debian or Ubuntu
sudo apt install -y foot

# Arch Linux
sudo pacman -S foot
```

### Make user specific config file
```shell
mkdir ~/.config/foot
cp /etc/xdg/foot/foot.ini ~/.config/foot/foot.ini
```

### If font size is too big or too small

#### 1. Edit foot config file
Uncomment and change config values:
```shell
# Set font type and size
font=monospace:size=12

# Set background transparency
[colors]
alpha=0.9
```

### If mouse pointer is huge

#### 1. Make user specific launch icon
```shell
cp /usr/share/applications/org.codeberg.dnkl.foot.desktop ~/.local/share/applications
```

#### 2. Edit launch icon
Change `Exec=foot` to `Exec=env XCURSOR_SIZE=12 foot`

## Setup Tmux terminal multiplexer

### Install Tmux
```shell
# Debian or Ubuntu
sudo apt install -y tmux

# Arch Linux
sudo pacman -S tmux

# RHEL or CentOS
yum install tmux

# Fedora
dnf install tmux

# openSUSE
zypper install tmux
```

### Add Tmux Plugin Manager
```shell
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm
```

### Create user specific config file

#### 1. Create new file
```shell
touch ~/.config/tmux/tmux.conf
```

#### 2. Add config values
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
set -g @plugin 'dracula/tmux'

# Dracula theme setup
set -g @dracula-plugins "cpu-usage ram-usage"

# Initialize TMUX plugin manager (keep this line at the very bottom of tmux.conf)
run '~/.config/tmux/plugins/tpm/tpm'
```

#### 3. Start tmux and install plugins
```shell
tmux
```

Press `Ctrl-b Shift-i`
You should see in the terminal that the plugins are installed.