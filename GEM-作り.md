# GEM テンプレートの作成
```bash
bundle gem <GEM 名> -t
```

# Rakefile
```bash
require 'rake/extensiontask'

Rake::ExtensionTask.new('<GEM 名>') do |ext|
  ext.lib_dir = 'ext'
end
```
を追加

# <GEM 名>.gemspec
概要や説明、ホームページを設定する。

## ライブラリ場所の設定
```rb
spec.require_paths = %w[lib ext]
```

## バージョンの変更
```rb
spec.required_ruby_version = '>= 2.5.0'
```
に変更。

## ライセンスの設定
```rb
spec.license = 'MIT'
```

## 依存するライブラリの追加
```rb
spec.add_runtime_dependency '<GEM 名>'
```

# ビルドの設定
```rb
spec.extensions    = %w[ext/cuda/nmf/extconf.rb]
```

# 開発環境依存パッケージの設定
```rb
spec.add_development_dependency 'rake-compiler'
```

# Gemfile
`gemspec` 以下を削除

# `ext/<GEM 名>` を作成
```bash
mkdir -p ext/<GEM 名>
```

# +Rust
```bash
cd ext/<GEM 名>
cargo new rustby --lib
```

```toml
[lib]
crate-type = ["cdylib"]
```