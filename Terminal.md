🠈 **[Home](Home)**

Setup an alternative terminal emulator.

Choose whatever terminal emulator you like, i.e.:
* Foot - [https://codeberg.org/dnkl/foot](https://codeberg.org/dnkl/foot)
* Ghostty - [https://ghostty.org](https://ghostty.org)
* Kitty - [https://sw.kovidgoyal.net/kitty](https://sw.kovidgoyal.net/kitty)
* Alacritty - [https://alacritty.org](https://alacritty.org)

## 1. Setup Foot terminal
A fast, lightweight and minimalistic Wayland terminal emulator.

### 1.1. Install Foot
```shell
# Debian or Ubuntu
sudo apt install -y foot

# Arch Linux
sudo pacman -S foot
```

### 1.2. Fetch config files
Do sparse checkout of the foot specific config from this repository. 
```shell
cd ~
git sparse-checkout add .config/foot/
```
This requires that the repository has been cloned into the home directory and sparse checkout enabled.

See [Git](Git) for details.

Alternatively, copy the default `foot.ini` file into you user specific settings.
```shell
mkdir ~/.config/foot
cp /etc/xdg/foot/foot.ini ~/.config/foot/foot.ini
```

## 2. Troubleshooting

### 2.1. If font size is too big or too small

#### 2.1.1. Edit foot config file
Uncomment and change config values:
```shell
# Set font type and size
font=JetBrainsMono Nerd Font:size=12

# Set background transparency
[colors]
alpha=0.9
```

### 2.2. If mouse pointer is huge

#### 2.1.1. Make user specific launch icon
```shell
cp /usr/share/applications/org.codeberg.dnkl.foot.desktop ~/.local/share/applications
```

#### 2.1.2. Edit launch icon
Change `Exec=foot` to `Exec=env XCURSOR_SIZE=12 foot`