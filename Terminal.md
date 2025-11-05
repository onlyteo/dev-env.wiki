🠈 **[Home](Home)**

Setup an alternative terminal emulator.

Choose whatever terminal emulator you like, i.e.:
* Foot - [https://codeberg.org/dnkl/foot](https://codeberg.org/dnkl/foot)
* Ghostty - [https://ghostty.org](https://ghostty.org)
* Kitty - [https://sw.kovidgoyal.net/kitty](https://sw.kovidgoyal.net/kitty)
* Alacritty - [https://alacritty.org](https://alacritty.org)

## Setup Foot terminal
A fast, lightweight and minimalistic Wayland terminal emulator.

### Install Foot
```shell
# Debian or Ubuntu
sudo apt install -y foot

# Arch Linux
sudo pacman -S foot
```

### Sparse checkout repository

Do a sparse clone of this repository. Only need to be done once.
```shell
cd ~
git clone --filter=blob:none --sparse git@github.com:onlyteo/dev-env.git .
```

Do sparse checkout of the foot specific config from this repository. 
```shell
cd ~
git sparse-checkout init --cone
git sparse-checkout add .config/foot/
git sparse-checkout add .config/tmux/
git sparse-checkout add .config/nvim/
git checkout
```

Alternatively, copy the default `foot.ini` file into you user specific settings.
```shell
mkdir ~/.config/foot
cp /etc/xdg/foot/foot.ini ~/.config/foot/foot.ini
```

### Troubleshooting

#### If font size is too big or too small

##### 1. Edit foot config file
Uncomment and change config values:
```shell
# Set font type and size
font=JetBrainsMono Nerd Font:size=12

# Set background transparency
[colors]
alpha=0.9
```

#### If mouse pointer is huge

##### 1. Make user specific launch icon
```shell
cp /usr/share/applications/org.codeberg.dnkl.foot.desktop ~/.local/share/applications
```

##### 2. Edit launch icon
Change `Exec=foot` to `Exec=env XCURSOR_SIZE=12 foot`