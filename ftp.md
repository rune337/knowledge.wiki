ftp接続
sftp -oPort=ポート番号 ユーザ名@IPアドレス

```
sftp -oPort=22 root@192.168.3.16
```

```
sftp -oPort=22 root@192.168.3.16
root@192.168.3.16's password: 
Connected to 192.168.3.16.
sftp> 
sftp> 
```



ftp接続になるのでおきたいファイルをput<br/>
持ってきたいファイルはget<br/>

ftp接続先はls、cd<br/>
ローカルはlls、lcd<br/>
