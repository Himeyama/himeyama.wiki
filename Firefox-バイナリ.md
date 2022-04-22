```sh
# ダウンロード
wget https://download-installer.cdn.mozilla.net/pub/firefox/releases/99.0.1/linux-x86_64/ja/firefox-99.0.1.tar.bz2 -P /tmp

# 解凍
tar xvf /tmp/firefox-99.0.1.tar.bz2

# 配置
sudo cp -r firefox /usr/lib

rm -rf firefox /tmp/firefox-99.0.1.tar.bz2
```