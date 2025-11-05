🠈 **[Home](Home)**

Setup of Git and related config.

## Git CLI

### 1. Install Git CLI
```shell
# Debian or Ubuntu
sudo apt install -y git

# Arch Linux
sudo pacman -S git

# RHEL or Centos
yum install -y git

# Fedora
sudo dnf install -y git

# openSUSE
sudo zypper in git
```

### 2. Git CLI config files
Perform a sparse checkout of this repository into your home directory.
```shell
cd ~
git init
git remote add origin git@github.com:onlyteo/dev-env.git
git fetch origin
git sparse-checkout init --cone
git checkout -t origin/main
```

This will only fetch the files in the root of the repository, like `.gitconfig`, `.gitignore_global` etc.

## Git Delta
Diff tool for Git [https://github.com/dandavison/delta](https://github.com/dandavison/delta).

### 1. Install
```shell
sudo apt install -y git-delta
```

### 2. Update .gitconfig
```ini
[core]
    pager = delta
[interactive]
    diffFilter = delta --color-only
[delta]
    navigate = true    # use n and N to move between diff sections
    # delta detects terminal colors automatically; set one of these to disable auto-detection
    # dark = true
    # light = true
[merge]
    conflictstyle = zdiff3
```

## GitHub CLI

### 1. Add APT repo
```shell
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/github-cli.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/trusted.gpg.d/github-cli.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo chmod 644 /etc/apt/trusted.gpg.d/github-cli.gpg /etc/apt/sources.list.d/github-cli.list
```

### 2. Install GitHub CLI
```shell
sudo apt update
sudo apt install -y gh
```
