🠈 **[Home](Home)**

Setup of the ZSH shell and related config.

## ZSH Setup

### 1. Install ZSH
```shell
sudo apt install zsh
```

### 2. Install Oh My Zsh
```shell
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### 3. Add custom theme
```shell
cd ~/.oh-my-zsh/custom/themes
git clone https://github.com/dracula/zsh.git
```

### 4. Add custom plugins
```shell
cd ~/.oh-my-zsh/custom/plugins
git clone https://github.com/zsh-users/zsh-autosuggestions.git
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git
```

### 5. Modify ZSH config
Set `ZSH_THEME="zsh/dracula"` in `~/.zshrc`.

Update ZSH plugins in `~/.zshrc`.
```shell
plugins=(
   git
   gradle
   docker
   docker-compose
   zsh-autosuggestions
   zsh-syntax-highlighting
)
```
