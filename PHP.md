```
接続テスト
php test.php

カレントディレクトリをドキュメントルートにして起動
php -S localhost:8000

の閉じタグはhtmlとphp混在する時だけ、phpのみなら省略可能
?>

<?php
echo "Hello";
?>
<p>HTML here</p>

<?php
try {
    $pdo = new PDO("mysql:host=192.168.56.3;dbname=wiki_db;charset=utf8mb4", "wikiuser", "4869Niko!");
    echo "接続成功";
} catch (PDOException $e) {
    echo "接続失敗: " . $e->getMessage();
}
```

エラー
```
=== SQL ERROR 2025-12-11T12:09:43+00:00 ===
SQLSTATE[22001]: String data, right truncated: 1406 Data too long for column 'content' at row 1

```

原因
```
content カラムの容量不足（Quill の HTML が長すぎる）
Data too long for column 'content'
つまり MySQL の content カラムが TEXT（最大 65KB）しかない
→ 画像タグ (<img src=...>) を含む Quill の HTML は 65KB を超える
→ だから INSERT で落ちる。

即解決方法：content を LONGTEXT に変更する
これ 1 行で解決するやつ。
dbを変えた

MySQL にログインして次を実行：
これで最大サイズ：
ALTER TABLE posts MODIFY content LONGTEXT;

TEXT: 65KB
MEDIUMTEXT: 16MB
LONGTEXT: 4GB ← これにするべき
```