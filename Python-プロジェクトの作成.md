# 依存
> Poetry のインストール
```sh
python -m pip install poetry
```

# プロジェクトの作成
> テンプレートの生成
```sh
poetry new PROJECT_NAME
```

> Python のバージョンの確認と変更
```
# pyproject.toml の [tool.poetry.dependencies] にあるバージョンを変更。
[tool.poetry.dependencies]
python = "^3.9"
```

> 依存パッケージの追加
```sh
poetry add PIP_PACKAGE
```


