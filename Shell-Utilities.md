🠈 **[Home](Home)**

Utilities and tools for the shell.

## Install shell utilities

### 1. Install common utilities
Ensure that common utilities and present.
```shell
# Debian, Ubuntu
sudo apt install -y tar bzip2 gzip gpg ssh vim zip unzip curl wget build-essential dkms net-tools ca-certificates apt-transport-https
```

### 2. Install advanced utilities
Optionally install advanced utilities.
```shell
# Debian, Ubuntu
sudo apt install -y jq yq fx px bat fzf autojump duf dust
```

* **jq** - like `sed` for JSON data
* **yq** - like `sed` for YAML data
* **fx** - JSON viewer and processor [https://github.com/antonmedv/fx](https://github.com/antonmedv/fx)
* **px** - Alternative to the `ps`, `top` and `pstree` commands [https://github.com/walles/px](https://github.com/walles/px)
* **bat** - Alternative to the `cat` or `less` command [https://github.com/sharkdp/bat](https://github.com/sharkdp/bat)
* **fzf** - Fuzzy search alternative to the `find` command [https://github.com/junegunn/fzf](https://github.com/junegunn/fzf)
* **autojump** - Alternative to the `cd` command [https://github.com/wting/autojump](https://github.com/wting/autojump)
* **duf** - Alternative to the `df` command [https://github.com/muesli/duf](https://github.com/muesli/duf)
* **dust** - Alternative to the `du` command [https://github.com/bootandy/dust](https://github.com/bootandy/dust)

### eza
Alternative to the `ls` command.
https://github.com/eza-community/eza

#### 1. Add APT repo
```shell
curl -fsSL https://raw.githubusercontent.com/eza-community/eza/main/deb.asc | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/gierens.gpg
echo "deb [signed-by=/etc/apt/trusted.gpg.d/gierens.gpg] http://deb.gierens.de stable main" | sudo tee /etc/apt/sources.list.d/gierens.list > /dev/null
sudo chmod 644 /etc/apt/trusted.gpg.d/gierens.gpg /etc/apt/sources.list.d/gierens.list
```

#### 2. Install eza
```shell
sudo apt update
sudo apt install -y eza
```