> 仮想ディスクの作成
```sh
qemu-img create -f qcow2 ubuntu-22.04.qcow2 32G
```

> DVD ブート
```sh
qemu-system-x86_64 -hda ubuntu-22.04.qcow2 -m 4G -cdrom /mnt/c/Users/hikari/Downloads/ubuntu-22.04-desktop-amd64.iso -boot d --enable-kvm -usb -smp 6
```

> 起動
```sh
qemu-system-x86_64 -hda ubuntu-22.04.qcow2 -m 4G --enable-kvm -usb -smp 6
```