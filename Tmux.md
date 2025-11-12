🠈 **[Home](Home)**

Setup of the tmux terminal multiplexer and related config.

## Tmux Setup

### 1. Install Tmux
```shell
sudo apt install tmux
```

### 2. Symlink config files
Symlink the tmux specific config from this repository into the home directory. 
```shell
cd ~/.config
ln -s ./onlyteo/dev-env/tmux
```
This requires that this repository has been cloned into the home directory at `~/.config/onlyteo/dev-env`.

### 3. Install the Tmux Plugin Manager
```shell
mkdir -p ~/.config/tmux/plugins
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm
```

### 4. Install Tmux plugins
Start Tmux using the command:
```shell
tmux
```

Install plugins with the key combination:
```shell
Ctrl-b Shift-i
```

