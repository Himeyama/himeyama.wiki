## Dashboard を有効化
```bash
microk8s enable dashboard
```

## トークンの取得
```bash
microk8s kubectl -n kube-system describe secret default-token-mhfnd
```

## Dashboard をブラウザからアクセス可能に
```bash
microk8s kubectl port-forward -n kube-system service/kubernetes-dashboard 10443:443
```

https://localhost:10443 からアクセス可能