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

### 2. Create LUA based config file
```shell
mkdir ~/.config/nvim
touch ~/.config/nvim/init.lua
```

### 3. Add config setup to `~/.config/nvim/init.lua`
This changes to speces-for-tabs and a a tab size of 2 spaces.
It also imports config for the lazy.nvim plugin manager, which we will set up in step 4. 

```lua
-- Fix speces-for-tabs
vim.cmd("set expandtab")
vim.cmd("set tabstop=2")
vim.cmd("set softtabstop=2")
vim.cmd("set shiftwidth=2")

-- Add lazy.nvim plugin manager
require("config.lazy")
```

### 4. Add the lazy.nvim plugin manager
Create folder layout and config file
```shell
mkdir -p ~/.config/nvim/lua/{config,plugins}
touch ~/.config/nvim/lua/config/lazy.lua
```

Add lazy.nvim config to `~/.config/nvim/lua/config/lazy.lua`
```lua
-- Bootstrap lazy.nvim
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not (vim.uv or vim.loop).fs_stat(lazypath) then
  local lazyrepo = "https://github.com/folke/lazy.nvim.git"
  local out = vim.fn.system({ "git", "clone", "--filter=blob:none", "--branch=stable", lazyrepo, lazypath })
  if vim.v.shell_error ~= 0 then
    vim.api.nvim_echo({
      { "Failed to clone lazy.nvim:\n", "ErrorMsg" },
      { out, "WarningMsg" },
      { "\nPress any key to exit..." },
    }, true, {})
    vim.fn.getchar()
    os.exit(1)
  end
end
vim.opt.rtp:prepend(lazypath)

local plugins = {}
local options = {}

-- Setup lazy.nvim
require("lazy").setup(plugins, options)
```


