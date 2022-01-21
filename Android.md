> apk の場所を検索
```ps1
adb -s <Device ID> shell pm list packages -f `| grep <APP ID>
```

> apk の転送
```ps1
adb -s STP0220416003856 pull /data/app/xxx/base.apk
```

> WSA に接続
```ps1
adb connect 127.0.0.1:58526
```

> WSA にアプリをインストール
```ps1
adb -s 127.0.0.1:58526 install ./base.apk
```