🠈 **[Home](Home)**

Setup of the tmux terminal multiplexer and related config.

## Tmux Setup

### 1. Install Tmux
```shell
sudo apt install tmux
```

### 2. Fetch config files
Do sparse checkout of the tmux specific config from this repository. 
```shell
cd ~
git sparse-checkout add .config/tmux/
```
This requires that the repository has been cloned into the home directory and sparse checkout enabled.

See [Git](Git) for details.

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

