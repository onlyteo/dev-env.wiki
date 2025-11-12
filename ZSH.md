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

#### 2.1. Add custom theme
```shell
git clone https://github.com/dracula/zsh.git ~/.oh-my-zsh/custom/themes/dracula
```

#### 2.2. Add custom plugins
```shell
git clone https://github.com/zsh-users/zsh-autosuggestions.git ~/.oh-my-zsh/custom/plugins
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ~/.oh-my-zsh/custom/plugins
```

#### 2.3. Modify ZSH config
Update ZSH theme in `~/.zshrc`.
```shell
ZSH_THEME="zsh/dracula"

DRACULA_ARROW_ICON=" > "
DRACULA_DISPLAY_CONTEXT=1
DRACULA_DISPLAY_FULL_CWD=1
DRACULA_DISPLAY_TIME=1
DRACULA_TIME_FORMAT="%T"
```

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
