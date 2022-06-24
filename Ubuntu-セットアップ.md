```bash
sudo apt update
sudo apt install -y gettext sassc gnome-tweaks gnome-shell-extension-ubuntu-dock \
    gnome-shell-extensions gnome-shell-extension-prefs

```

```bash
vncserver -geometry 1152x864
```

```bash
# gnome 拡張機能一覧
gnome-extensions list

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