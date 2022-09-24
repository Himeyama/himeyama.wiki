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

## パスの追加
```bash
sudo /usr/local/texlive/2022/bin/x86_64-linux/tlmgr path add
```

## fstab
```bash
/dev/sdd1 /mnt/texlive ext4 defaults 0 0
```

## 作業ログ
```bash
mount=g
mkdir -p /mnt/$mount/usr/local/texlive
mkdir -p /mnt/$mount/.texlive2022
mkdir -p /mnt/$mount/texmf
ln -s /mnt/$mount/.texlive2022 ~/.texlive2022
sudo ln -s /mnt/$mount/usr/local/texlive /usr/local/texlive
ln -s /mnt/$mount/texmf ~/texmf
```