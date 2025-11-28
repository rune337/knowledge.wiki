gitの開始、.gitを作ってローカルリポジトリとする
```
git init
```

git statusの確認、変更したファイルがあるかの確認
```
git status
```

gitの追加これは変更の追加
```
git add .
```

コミット内容の説明を書く
```
git commit -m "first commit" 
```

git statusの確認
```
git status
```

コミットに表示するユーザ名
```
git config --global user.name "Amadeus" 
```

コミットに表示するメールアドレス
```
git config --global user.email
```

git hubのリポジトリをローカルリポジトリにoriginとして登録
```
git remote add origin https://github.com/rune337/Wiki.git
```

mainブランチにpush
```
git push -u origin main
```

パスワードにはPersonal Access Token（PAT）が必要
```
PATの作り方
GitHubの右上のプロフィール → Settings → Developer settings → Personal access tokens → Tokens (classic)

権限もつける
下のテキストボックスみたいなところでAdd permission > select repository permissionでコンテンツを選択 > Read and writeにする
別でうまくいかないときRepository security advisoriesをread and writeで追加したらいった
```

