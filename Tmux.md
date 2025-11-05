🠈 **[Home](Home)**

Setup of the tmux terminal multiplexer and related config.

## Tmux Setup

### Install Tmux
```shell
sudo apt install tmux
```

### Fetch config files
Do sparse checkout of the tmux specific config from this repository. 
```shell
cd ~
git sparse-checkout add .config/tmux/
``` 

### Install the Tmux Plugin Manager
```shell
mkdir -p ~/.config/tmux/plugins
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm
```

### Install Tmux plugins with the following key combinations
```shell
Ctrl-b Shift-i
```

