## インストールとサービス開始

```bash
sudo apt install xrdp
sudo adduser xrdp ssl-cert

# 誰でも X を起動できるようにする
sed -e 's/allowed_users=console/allowed_users=anybody/g' /etc/X11/Xwrapper.config | sudo tee /etc/X11/Xwrapper.co
nfig

sudo service xrdp restart
```

> **Note**
> 
> サービスが起動しない場合 (Ubuntu 22.04)
> ```bash
> lsof -i tcp:3389
> ```
> 
> で `gnome-rem` が存在する場合、「共有」が有効なため無効にする。
> 
> ```bash
> pkill gnome-rem
> ```

## 接続
Windows 11 でログインする。
"Xorg" モードで、ユーザー名、パスワードを入力してログインする。


## ubuntu-dock の表示と設定
```bash
gnome-extensions enable ubuntu-dock@ubuntu.com
```
