```bash
sudo apt update
sudo apt install -y openssh-server
```

```bash
# 起動時にサービスを起動
sudo update-rc.d ssh enable

# サービスを起動
sudo invoke-rc.d ssh start
```