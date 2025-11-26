ログイン

```
mysql -u ユーザ名 -p
パスワード対話で入力
```
```
mysql -u root -p
```

```
実行結果
mysql -u root -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 14
Server version: 8.4.6 MySQL Community Server - GPL

Copyright (c) 2000, 2025, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 

```

データベース一覧
```
show databases;
```

```
実行結果
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.01 sec)

mysql> 
```


データベース作成
```
create database　databaseName;
```

```
実行結果
mysql> create database acts_output;
Query OK, 1 row affected (0.01 sec)

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| acts_output        |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.01 sec)
```
<br/>

テーブルから全データ取得
```
SELECT * FROM `databaseName`;
```


# データインポート
###  1. 前提条件
MySQL 8.x 系<br/>
CSV ファイルが /var/lib/mysql-files/ に配置されている<br/>
MySQL サーバーが --secure-file-priv を有効にしている<br/>
テーブルが存在するか、作成できること<br/><br/>

### 2. CSV ファイル準備
```
CSVファイル例：
id,mn_id,time,sub,action
1071169,259,2020-08-01 00:21:25,login,
1071170,259,2020-08-01 00:21:27,main,
1071172,259,2020-08-01 00:21:36,practice_c,"kiai_mini,kiai_mini,md5_mini,kiai_mini,kiai_mini"
```

注意<br/>
カンマ区切り<br/>
囲み文字 " " がある場合がある<br/>
改行コードはUNIX形式が望ましい<br/><br/>

### 3. 改行コードを統一
Windows環境などから作られたCSVはCRLF改行の場合があります。<br/>
MySQLで正しく読み込むため、UNIX形式に変換します。<br/>

 CentOS / RHEL
```
sudo yum install dos2unix -y  
```

またはCentOS 9+
```
sudo dnf install dos2unix -y 
```

```
dos2unix /var/lib/mysql-files/acts_output.csv
```

確認：<br/>
file /var/lib/mysql-files/acts_output.csv<br/>
→ "UTF-8 Unicode text" が出る<br/><br/>



### 4. テーブル構造確認・作成
CSV列に合わせたテーブルを作ります。<br/>
例：<br/>
```
DROP TABLE IF EXISTS acts_output;

CREATE TABLE acts_output (
  id INT PRIMARY KEY,
  mn_id INT,
  `time` DATETIME,
  sub VARCHAR(255),
  action TEXT
);
```

ポイント：<br/>
action カラムは長い文字列になる場合があるので TEXT 型推奨<br/>
必要に応じて VARCHAR(1000) 等でも可<br/><br/>

### 5. LOAD DATA 実行
囲み文字 " " に対応し、改行コードにも対応するための構文：<br/>

```
LOAD DATA INFILE '/var/lib/mysql-files/acts_output.csv'
INTO TABLE acts_output
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 LINES
(id, mn_id, `time`, sub, action);
```
説明：<br/>
FIELDS TERMINATED BY ',' → カンマ区切り<br/>
OPTIONALLY ENCLOSED BY '"' → 囲み文字 " " を処理<br/>
LINES TERMINATED BY '\n' → 改行コード指定（UNIX形式）<br/>
IGNORE 1 LINES → ヘッダー行を無視<br/>
(id, mn_id, time, sub, action) → 読み込むカラム指定<br/><br/>

### 6. トラブルシューティング
(a) ERROR 1290 (HY000): The MySQL server is running with --secure-file-priv<br/>
→ ファイルは /var/lib/mysql-files/ に置く必要があります。<br/>

(b) ERROR 13 (HY000): Permission denied<br/>
→ ファイル・ディレクトリのパーミッションを修正：<br/>
sudo chown mysql:mysql /var/lib/mysql-files/acts_output.csv<br/>
sudo chmod 644 /var/lib/mysql-files/acts_output.csv<br/>
sudo chmod 755 /var/lib/mysql-files<br/>

(c) ERROR 1406 (22001): Data too long for column<br/>
→ カラム型を TEXT に変更：<br/>

ALTER TABLE acts_output MODIFY COLUMN action TEXT;<br/>
(d) 改行や囲み文字で失敗<br/>
→ 改行コード変換 + OPTIONALLY ENCLOSED BY '"' 指定<br/><br/>

### 7. 成功確認<br/>
```
SELECT COUNT(*) FROM acts_output;
例：
+----------+
| COUNT(*) |
+----------+
|   142565 |
+----------+
```
<br/>

### 8. 次回以降のポイント<br/>
改行コード変換は必須チェック<br/>
OPTIONALLY ENCLOSED BY '"' を必ず指定<br/>
カラム型の長さに注意<br/>
--secure-file-priv の制限を理解<br/>

### 9 コマンドメモ

データベース選択
```
 use wiki_db;
```

テーブル作成
```
CREATE TABLE IF NOT EXISTS posts (
id INT AUTO_INCREMENT PRIMARY KEY,
title VARCHAR(255) NOT NULL,
content TEXT NOT NULL,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

意味
```
CREATE TABLE IF NOT EXISTS posts
「posts という名前のテーブルが存在しなければ作る」。

id INT AUTO_INCREMENT PRIMARY KEY
投稿ごとに 自動で連番ID を付ける。
例：1, 2, 3, 4…

title VARCHAR(255) NOT NULL
タイトル（255文字以内）。
NOT NULL → 空欄禁止。

content TEXT NOT NULL
本文（長文OK）。
TEXT は数万文字以上入れられる。

created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
投稿した瞬間の時刻を自動記録。

ENGINE=InnoDB
InnoDB ストレージエンジン（通常これ）。

DEFAULT CHARSET=utf8mb4
日本語・絵文字を安全に保存する文字コード設定。
```

全カラム表示
```
SELECT * FROM テーブル名

```