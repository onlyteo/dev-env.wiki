🠈 **[Home](Home)**

Utilities and tools for the shell.

## 1. Install shell utilities

### 1.1. Install common utilities
Ensure that common utilities and present.
```shell
# Debian, Ubuntu
sudo apt install -y tar bzip2 gzip gpg ssh vim zip unzip curl wget build-essential dkms net-tools ca-certificates apt-transport-https

# Arch Linux
sudo pacman -S tar bzip2 gzip gnupg openssh vim zip unzip curl wget base-devel net-tools ca-certificates
```

### 1.2. Install advanced utilities
Optionally install advanced utilities.
```shell
# Debian, Ubuntu
sudo apt install -y jq yq px bat fzf

# Arch Linux
sudo pacman -S jq yq fx bat fzf eza
```

* **jq** - like `sed` for JSON data
* **yq** - like `sed` for YAML data
* **fx** - JSON viewer and processor [https://github.com/antonmedv/fx](https://github.com/antonmedv/fx) - NO APT PACKAGE
* **px** - Alternative to the `ps`, `top` and `pstree` commands [https://github.com/walles/px](https://github.com/walles/px) - NO PACMAN PACKAGE
* **bat** - Alternative to the `cat` or `less` command [https://github.com/sharkdp/bat](https://github.com/sharkdp/bat)
* **fzf** - Fuzzy search alternative to the `find` command [https://github.com/junegunn/fzf](https://github.com/junegunn/fzf)
* **eza** - Alternative to the `ls` command [https://github.com/eza-community/eza](https://github.com/eza-community/eza)


#### 1.2.1. eza on Debian/Ubuntu

##### 1.2.1.1. Add APT repo
```shell
curl -fsSL https://raw.githubusercontent.com/eza-community/eza/main/deb.asc | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/gierens.gpg
echo "deb [signed-by=/etc/apt/trusted.gpg.d/gierens.gpg] http://deb.gierens.de stable main" | sudo tee /etc/apt/sources.list.d/gierens.list > /dev/null
sudo chmod 644 /etc/apt/trusted.gpg.d/gierens.gpg /etc/apt/sources.list.d/gierens.list
```

##### 1.2.1.2. Install eza
```shell
sudo apt update
sudo apt install -y eza
```