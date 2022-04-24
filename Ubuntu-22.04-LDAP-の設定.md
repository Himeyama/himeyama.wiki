```sh
sudo apt update
sudo apt install libnss-ldapd ldap-auth-config
```

> nslcd の設定
```sh
sudo dpkg-reconfigure nslcd
```

> LDAP server Uniform Resource Identifier:
```
ldap://ip:port/
```

> LDAP サーバの検索ベース:
```
dc=example,dc=com
```

## 設定する名前サービス (/etc/nsswhich.conf):
> TUI で設定
```sh
sudo dpkg-reconfigure libnss-ldapd
```

```diff
- passwd:         files systemd
+ passwd:         files systemd ldap
- group:          files systemd
+ group:          files systemd ldap
- shadow:         files
+ shadow:         files ldap
- hosts:          files mdns4_minimal [NOTFOUND=return] dns
+ hosts:          files mdns4_minimal [NOTFOUND=return] dns ldap
```

> LDAP account for root:
```
cn=admin,dc=example,dc=com
```

## ホームディレクトリの自動生成
> TUI で追加
```sh
sudo pam-auth-update
```

> 手動で追加する場合は /etc/pam.d/common-session に以下を追加
```
session optional                        pam_mkhomedir.so
```
