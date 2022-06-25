```bash
sudo apt update
sudo apt install -y xfce4
# Japan 55
# Japanese 1
# gdm3 1

# xrdp のインストール
sudo apt install -y xrdp

# xsession を xfce4 に設定
echo xfce4-session > ~/.xsession

# サービスを開始
sudo service xrdp start
```

:::note yaru テーマのインストール
```bash
sudo apt install -y yaru-theme-gtk yaru-theme-icon

xfconf-query -c xsettings -np '/Net/IconThemeName' -s 'Yaru'
xfconf-query -c xsettings -np '/Net/ThemeName' -s 'Yaru-dark'
```
:::