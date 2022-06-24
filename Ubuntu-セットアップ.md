```bash
wget -q https://www.ubuntulinux.jp/ubuntu-ja-archive-keyring.gpg -O- | sudo apt-key add -
wget -q https://www.ubuntulinux.jp/ubuntu-jp-ppa-keyring.gpg -O- | sudo apt-key add -
sudo wget https://www.ubuntulinux.jp/sources.list.d/focal.list -O /etc/apt/sources.list.d/ubuntu-ja.list

sudo apt update
sudo apt install -y gettext sassc gnome-tweaks gnome-shell-extension-ubuntu-dock \
    gnome-shell-extensions gnome-shell-extension-prefs \
    language-pack-ja manpages-ja ubuntu-defaults-ja \
    yaru-theme-icon yaru-theme-gtk yaru-theme-gnome-shell \
    xrdp
```

# VNC
```bash
vncserver -geometry 1152x864
```

> .vnc/xstartup
```bash
#!/bin/sh
exec gnome-session
```

## xrdp
```bash
echo export GNOME_SHELL_SESSION_MODE=ubuntu | tee -a ~/.bashrc
echo export XDG_CURRENT_DESKTOP=ubuntu:GNOME | tee -a ~/.bashrc
```

> 接続
```ps1
ssh sakura -L13389:localhost:3389
```

# Ubuntu Dock
```bash
# gnome 拡張機能一覧
# gnome-extensions list

gnome-extensions enable ubuntu-dock@ubuntu.com
gsettings set org.gnome.shell disable-user-extensions false
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'DYNAMIC'
gsettings set org.gnome.shell.extensions.dash-to-dock customize-alphas true
gsettings set org.gnome.shell.extensions.dash-to-dock background-opacity 0.8
gsettings set org.gnome.shell.extensions.dash-to-dock max-alpha 0.8
gsettings set org.gnome.shell.extensions.dash-to-dock show-apps-at-top true
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-shrink true
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed true
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 30
```

## User Theme
```bash
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
gsettings set org.gnome.shell.extensions.user-theme name Yaru-red-dark
gsettings set org.gnome.desktop.wm.preferences button-layout appmenu:minimize,maximize,close
```

## Yaru
```bash
gsettings set org.gnome.desktop.interface gtk-theme Yaru-red-dark
gsettings set org.gnome.desktop.sound theme-name Yaru
gsettings set org.gnome.desktop.interface icon-theme Yaru-red-dark
gsettings set org.gnome.desktop.interface cursor-theme Yaru
```

## Wallpaper
```bash
gsettings set org.gnome.desktop.background picture-uri /usr/share/backgrounds/canvas_by_roytanck.jpg
```