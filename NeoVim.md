🠈 **[Home](Home)**

Setup the NeoVim terminal editor.

## Setup NeoVim

### 1. Install NeoVim
```shell
# Debian or Ubuntu
sudo apt install -y neovim

# Arch Linux
sudo pacman -S neovim

# RHEL or Centos
yum install -y neovim

# Fedora
sudo dnf install -y neovim

# openSUSE
sudo zypper in neovim
```

### 2. Fetch config files
Do sparse checkout of the NeoVim specific config from this repository.
```shell
cd ~
git sparse-checkout add .config/nvim/
```

This requires that the repository has been cloned into the home directory and sparse checkout enabled.

See [Git](Git) for details.