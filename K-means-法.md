# インスタンスの作成
```py
kmeans = KMeans(n_clusters=10, n_init=10, random_state=0)
```

## フィットさせる
```py
X["Cluster"] = kmeans.fit_predict(X)
```