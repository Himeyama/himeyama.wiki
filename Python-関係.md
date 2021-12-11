# conda
## 仮想環境一覧
```py
conda info -e 
```

## 仮想環境作成
```py
conda create -n <NAME> python=3.8
```

## 仮想環境削除
```py
conda remove -n <NAME> --all
```

# インストール
> pip のアップデート
```
pip install --upgrade pip
```

> Pandas
https://pandas.pydata.org/docs/getting_started/install.html

```py
pip install pandas
```

> Tensorflow
https://www.tensorflow.org/install?hl=ja

```py
pip install tensorflow
```

> jupyterlab
https://jupyter.org/install

```py
pip install jupyterlab
```

> kaggle

https://www.kaggle.com/himeyama/account
から、[Create New API Token] をクリックし、`kaggle.json` をダウンロードし、`~/.kaggle/` 下に配置。
```py
pip install kaggle
```

> cudf
```bash
conda create -n rapids-21.12 -c rapidsai -c nvidia -c conda-forge rapids=21.12 python=3.8 cudatoolkit=
11.5 jupyterlab
```