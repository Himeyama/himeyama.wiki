## プロセスを取得 (ps / Get-Process)

### 主なオプション
|オプション|説明|
|:--|:--|
|-n (-Name)|プロセス名を指定|
|-id (-Id)|PID を指定|

> オプションなし
```ps1
> ps

Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
-------  ------    -----      -----     ------     --  -- -----------
...
```

> プロセス名を指定
```ps1
> ps -n firefox

Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
-------  ------    -----      -----     ------     --  -- -----------
    457      35    63712      94332       0.53   2692   1 firefox
    398      25    26640      33176       0.06   3608   1 firefox

```

> プロセス名 (一部) を指定
```ps1
> ps -n *pad

Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
-------  ------    -----      -----     ------     --  -- -----------
    697      36    47924      70292       0.39  25352   1 Notepad
    346      95    24520      62352       0.88  23204   1 wordpad

``

> PID を指定
```ps1
> ps -id 0

Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
-------  ------    -----      -----     ------     --  -- -----------
      0       0       60          8                 0   0 Idle
```

## プロセスの終了 (kill / Stop-Process)

### 主なオプション
|オプション|説明|
|:--|:--|
|-n (-Name)|プロセス名を指定|
|-id (-Id)|PID を指定|

```ps1
> kill -n notepad
```

```ps1
> 
```