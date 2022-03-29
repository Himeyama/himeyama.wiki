## プロセスを取得 (ps / Get-Process)

### 主なオプション
|オプション|説明|
|:--|:--|
|-n (-Name)|プロセス名を明示的に指定 (オプションがなくてもよい)|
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
> ps firefox

Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
-------  ------    -----      -----     ------     --  -- -----------
    457      35    63712      94332       0.53   2692   1 firefox
    398      25    26640      33176       0.06   3608   1 firefox

```

> プロセス名 (一部) を指定
```ps1
> ps *pad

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
|-id (-Id)|PID を明示的に指定 (オプションがなくてもよい)|

> プロセス名を指定しプロセスを終了
```ps1
> kill -n notepad
```

> PID を与えプロセスを終了
```ps1
> ps notepad

Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
-------  ------    -----      -----     ------     --  -- -----------
    690      36    47472      68880       0.42  26008   1 Notepad

> kill 26008
```

## プロセスの開始 (start / Start-Process)

### 主なオプション
|オプション|説明|
|:--|:--|
|-v runas (-Verb runAs)|管理者権限で起動|
|-wi h (-WindowStyle Hidden)|ウィンドウを表示せずに起動|

> プロセスの開始
```ps1
> start notepad
```

> 管理者権限でターミナルを起動 (-v runas)
```ps1
> start -v runas wt
```

> ウィンドウを表示せずに起動 (-wi h)
```ps1
> start -wi h notepad # ウィンドウは表示されない
> ps notepad

Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
-------  ------    -----      -----     ------     --  -- -----------
    634      34    36512      62848       0.28  21536   1 Notepad

```