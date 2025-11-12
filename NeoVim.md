🠈 **[Home](Home)**

Setup the NeoVim terminal editor.

## 1. Setup NeoVim

### 1.1. Install NeoVim
```shell
# Debian or Ubuntu
sudo apt install -y neovim

# Arch Linux
sudo pacman -S neovim
```

### 1.2. Symlink config files
Symlink the NeoVim specific config from this repository.
```shell
cd ~/.config
ln -s ./onlyteo/dev-env/nvim
```
This requires that this repository has been cloned into the home directory at `~/.config/onlyteo/dev-env`.

This requires that the repository has been cloned into the home directory and sparse checkout enabled.

See [Git](Git) for details.

## 2. Links
* [https://github.com/nvim-neo-tree/neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim)
* [https://github.com/nvim-treesitter/nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)
* [https://github.com/christoomey/vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator)