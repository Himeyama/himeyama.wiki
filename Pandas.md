# Pandas メモ
以下, Pandas のオブジェクトは `df`

## 読み込み
```py
df = pd.read_csv('train.csv')
```

## 列の取り出し
```py
df[['date','num_sold']]
```

## 条件
> 条件
```py
(df['country'] == 'Finland')
```

> 複数条件
```py
(df['country'] == 'Finland') & (df['store'] == 'Mart')
```

--- 

> CSV の書き込み

https://pandas.pydata.org/pandas-docs/stable/user_guide/10min.html#getting-data-in-out
```py
df.to_csv("foo.csv")
```

> pickle 書き込み

https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html#pickling
```py
df.to_pickle("foo.pkl")
```

> pickle 読み込み
```py
pd.read_pickle("foo.pkl")
```
