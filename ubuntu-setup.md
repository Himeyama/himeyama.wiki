LibreOffice の削除
===
```bash
libreoffice_packages=$(apt list libreoffice-* 2>/dev/null | sed -E 's/\/.*?$//g' | tail -n +2)
sudo apt purge -y $libreoffice_packages
```

拡張テーマのインストール
===
```bash
sudo apt install -y gnome-shell-extensions
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
```