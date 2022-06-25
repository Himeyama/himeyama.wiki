```bash
sudo apt update
sudo apt install -y xfce4
# Japan 55
# Japanese 1
# gdm3 1

# xrdp のインストール
sudo apt install -y xrdp

# 電源管理
sudo apt install -y xfce4-power-manager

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
xfconf-query -c xsettings -np '/Net/CursorThemeName' -s 'Yaru'
```
:::

:::note 日本語化
```bash
wget -q https://www.ubuntulinux.jp/ubuntu-ja-archive-keyring.gpg -O- | sudo apt-key add -
wget -q https://www.ubuntulinux.jp/ubuntu-jp-ppa-keyring.gpg -O- | sudo apt-key add -
sudo wget https://www.ubuntulinux.jp/sources.list.d/focal.list -O /etc/apt/sources.list.d/ubuntu-ja.list
sudo apt update

sudo apt install -y language-pack-ja manpages-ja ubuntu-defaults-ja
sudo update-locale LANG=ja_JP.UTF8
```
:::