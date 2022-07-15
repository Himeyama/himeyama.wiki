```bash
sudo apt install xrdp

sudo service xrdp status
sudo service xrdp start
```

> 起動しない場合 (Ubuntu 22.04)
```bash
lsof -i tcp:3389
```

で `gnome-rem` が存在する場合、「共有」が有効なため無効にする。

```bash
pkill gnome-rem
```
