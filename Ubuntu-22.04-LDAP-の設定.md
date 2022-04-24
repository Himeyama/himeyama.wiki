```sh
sudo apt update
sudo apt install libnss-ldapd ldap-auth-config
```

> LDAP server Uniform Resource Identifier:
```
ldap://ip:port/
```

> LDAP サーバの検索ベース:
```
dc=example,dc=com
```

> 設定する名前サービス (/etc/nsswhich.conf):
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
> /etc/pam.d/common-session に以下を追加
```
session optional        pam_mkhomedir.so skel=/etc/skel umask=0002
```

> /etc/nsswitch.conf の設定
```sh
sudo dpkg-reconfigure libnss-ldapd
```

> pam の設定
- [ ] ログイン時にホームディレクトリを作成する

```sh
sudo pam-auth-update
```

> nslcd の設定
```sh
sudo dpkg-reconfigure nslcd
```
