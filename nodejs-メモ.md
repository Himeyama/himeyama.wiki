# プロジェクトの作成
```bash
mkdir my-app
cd my-app

# package.json の作成
npm init -y
```

# `npm install`
## オプション
|オプション|機能|
|:--:|:--:|
|(なし), --save, -S|dependencies (package.json)|
|-D, --save-dev|devDependencies (package.json)|
|-g, --global|グローバル|

> 例: electron のインストール
```bash
npm i -D electron@latest
```

https://www.electronjs.org/ja/docs/latest/tutorial/quick-start

