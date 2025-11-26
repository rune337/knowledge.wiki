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