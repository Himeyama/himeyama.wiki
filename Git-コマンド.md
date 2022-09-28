## Git を始める
> バージョン確認
```sh
git --version
```

> 初期化
```sh
git init
```

> ユーザー名の設定
```sh
git config user.name "NAME"
```

## 新規ファイル
> リポジトリの状況を確認
```sh
git status
```

## ステージング
> `data.txt` をステージング
```sh
git add data.txt
```

> 変更があったファイルをすべてステージング
```sh
git add -A

# カレントディレクトリー以下に限定する場合は
# git add .
```

## コミット
> コミット
```sh
git commit -m 'MESSAGE'
```

> リポジトリの状況を短く
```sh
git status --short
```

> ステージングとコミットを一括で行う
ただし、初回のみステージング (`git add`) が必要
```sh
git commit -a -m 'MESSAGE'
```

> 変更履歴を見る
```sh
git log
```

## ヘルプ
> `git status` について調べる
```sh
git status -help
```

> 実行可能なコマンドをすべて表示する
```sh
git help --all
```

## ブランチ
> `hello-world` ブランチの作成
```sh
git branch hello-world
```

> ブランチ一覧を表示
```sh
git branch
```

> `hello-world` ブランチへ切り替え
```sh
git checkout hello-world
```

> `hello-world` ブランチの作成と切り替え
```sh
git checkout -b hello-world
```

> リモートブランチの削除
```sh
git push --delete origin <ブランチ名>
```

> 空のブランチの作成
```sh
git checkout --orphan <ブランチ名>
```

## リポジトリから秘密ファイルを削除
以下参照されたい。

https://docs.github.com/ja/enterprise-server@3.2/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository 


