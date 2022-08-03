```bash
sudo apt update
sudo apt install samba
sudo update-rc.d smbd enable
sudo service smbd start
```

```bash
mkdir ~/share
```

## 設定ファイルの変更
`/etc/samba/smb.conf` に以下を追加

```bash
[share]
  path = /home/<ユーザー名>/share
  writable = yes
  create mode = 0777
  directory mode = 0777
```

> パスワード生成
> 
> ```bash
> openssl rand -base64 6
> ```

## ユーザーの作成
```bash
sudo adduser <ユーザー名>
sudo pdbedit -a <ユーザー名>
```

