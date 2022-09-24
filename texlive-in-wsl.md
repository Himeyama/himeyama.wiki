## マウント
### ディスクを調べる
```bash
sudo fdisk -l
```

### WSL にマウントする
```bash
# マウントする
sudo mount -t ext4 /dev/sdc1 /mnt/texlive

# マウントの確認
df -h
```

## 作業ログ
```bash
cd /mnt/texlive
sudo chown 1000:1000 .
mkdir -p usr/local/texlive
mkdir -p .texlive2022
mkdir -p texmf
ln -s $(pwd)/.texlive2022 ~/.texlive2022
sudo ln -s $(pwd)/usr/local/texlive /usr/local/texlive
ln -s $(pwd)/texmf ~/texmf
```