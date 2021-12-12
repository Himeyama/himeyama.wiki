Pandas のオブジェクトは `df`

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
