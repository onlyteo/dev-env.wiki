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

### 1.2. Fetch config files
Do sparse checkout of the NeoVim specific config from this repository.
```shell
cd ~
git sparse-checkout add .config/nvim/
```

This requires that the repository has been cloned into the home directory and sparse checkout enabled.

See [Git](Git) for details.

## 2. Links
* [https://github.com/nvim-neo-tree/neo-tree.nvim](https://github.com/nvim-neo-tree/neo-tree.nvim)
* [https://github.com/nvim-treesitter/nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)
* [https://github.com/christoomey/vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator)