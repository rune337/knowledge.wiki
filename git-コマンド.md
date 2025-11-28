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


エラー
addで変更を追加していない時に出るエラー<br/>
git add .をして
git commit -m ''をするとコミットできる
```
git commit -m "css追加、htmlをphpに修正、投稿一覧をナビの下にタイトル表示" 
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   database.php
	modified:   delete.php
	modified:   main.css
	modified:   save.php
	deleted:    wiki.html
	modified:   wiki.php

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	list.php

no changes added to commit (use "git add" and/or "git commit -a")
```
