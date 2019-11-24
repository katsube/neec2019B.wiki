## 余裕ができたらやりたい設定
### 認証情報をキャッシュする
ファイルに記録してくれますが、平文で記録されるためあまりおすすめできません。
```
$ git config --global credential.helper 'store --file ~/.git_credentials'
```

以下の設定で「メモリ」上に24時間キャッシュされます。再起動をすると消えてしまいますが、こちらの方がおすすめです。
```
$ git config --global credential.helper 'cache --timeout=86400'
```


## その他
その他の初期設定については以下のページを参考にしてください。
* [Gitを使い始めたら一番最初にやりたい `git config`設定メモ](https://blog.katsubemakito.net/git/git-config-1st)