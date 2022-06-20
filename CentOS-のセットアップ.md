## .bashrc
```bash
PS1="\[\e]0;\u@\h: \w\a\]${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ "
```

## Gnome tweak
```bash
sudo yum update
sudo yum install gnome-tweak-tool
sudo yum install gnome-shell-extension-dash-to-dock
```

> 拡張機能有効
```bash
gnome-extensions enable dash-to-dock@gnome-shell-extensions.gcampax.github.com
```