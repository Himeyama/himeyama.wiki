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

## 作業ログ
```bash
sudo mkdir -p /mnt/texlive
sudo mount -t ext4 /dev/sdc1 /mnt/texlive
cd /mnt/texlive
sudo chown 1000:1000 .
mkdir -p usr/local/texlive
mkdir -p .texlive2022
mkdir -p texmf
ln -s $(pwd)/.texlive2022 ~/.texlive2022
sudo ln -s $(pwd)/usr/local/texlive /usr/local/texlive
ln -s $(pwd)/texmf ~/texmf
```

```bash
sudo apt install autofs
service autofs stop
echo /mnt/vhd /etc/texlive.ext4 | sudo tee -a /etc/auto.master
echo texlive -fstype=ext4,rw /dev/sdc1 | sudo tee -a /etc/texlive.ext4
sudo service autofs start
```