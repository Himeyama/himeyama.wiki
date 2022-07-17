## インストールとサービス開始

```bash
$ sudo apt install xrdp
```

以下はできない場合
---
```bash
$ sudo adduser xrdp ssl-cert

# 誰でも X を起動できるようにする
$ sed -e 's/allowed_users=console/allowed_users=anybody/g' /etc/X11/Xwrapper.config | sudo tee /etc/X11/Xwrapper.config

$ sudo service xrdp restart
```

> **Note**
> 
> サービスが起動しない場合 (Ubuntu 22.04)
> ```bash
> $ lsof -i tcp:3389
> ```
> 
> で `gnome-rem` が存在する場合、「共有」が有効なため無効にする。
> 
> ```bash
> $ pkill gnome-rem
> ```

> **Note**
> 
> サービスが起動しても、ポートが存在しない場合
> 
> 正しい設定になっていない可能性があるので変更する。
> ```bash
> $ sudo nano /etc/xrdp/xrdp.ini
> ```

## 接続
Windows 11 でログインする。
"Xorg" モードで、ユーザー名、パスワードを入力してログインする。


## dash-to-dock の表示と設定
```bash
sudo apt install -y git make sassc gettext gnome-shell
git clone https://github.com/micheleg/dash-to-dock.git
make -C dash-to-dock install

# 一度ログアウト
gnome-extensions enable dash-to-dock@micxgx.gmail.com
```

```bash
# Ubuntu Dock の設定
gnome-extensions enable ubuntu-dock@ubuntu.com
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed true
gsettings set org.gnome.shell.extensions.dash-to-dock extend-height true
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 30
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
gsettings set org.gnome.shell.extensions.dash-to-dock show-trash true
gsettings set org.gnome.shell.extensions.dash-to-dock show-apps-at-top true
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'FIXED'
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-shrink true
gsettings set org.gnome.shell.extensions.dash-to-dock running-indicator-style 'DOTS'

# テーマの設定
gsettings set org.gnome.desktop.interface cursor-theme 'Yaru'
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru'
gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
gsettings set org.gnome.desktop.sound theme-name 'Yaru'

# タイトルバーボタンの設定
gsettings set org.gnome.desktop.wm.preferences button-layout 'appmenu:minimize,maximize,close'
```