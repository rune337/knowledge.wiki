サーバー 1: CA サーバー (例: 192.168.3.17)

CA 設定と自己署名証明書の作成
192.168.3.17 サーバーで認証局 (CA) を作成

```
事前準備
yum install openssl


(1) CA のディレクトリ作成
mkdir -p ~/ca/{certs,crl,newcerts,private}
chmod 700 ~/ca/private
touch ~/ca/index.txt
echo 1000 > ~/ca/serial

(2) OpenSSL 設定ファイルの作成
cat > ~/ca/openssl.cnf <<EOF
[ ca ]
default_ca = CA_default

[ CA_default ]
dir               = /root/ca
certs             = \$dir/certs
crl_dir           = \$dir/crl
new_certs_dir     = \$dir/newcerts
database          = \$dir/index.txt
serial            = \$dir/serial
private_key       = \$dir/private/ca.key.pem
certificate       = \$dir/certs/ca.cert.pem

default_days      = 3650
default_md        = sha256
preserve          = no
policy            = policy_strict

[ policy_strict ]
commonName        = supplied

[ req ]
default_bits      = 2048
distinguished_name = req_distinguished_name
string_mask       = utf8only

[ req_distinguished_name ]
commonName        = Common Name (eg, YOUR name)
commonName_default = My Root CA

[ v3_ca ]
basicConstraints = critical,CA:TRUE
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer:always

[ server_cert ]
basicConstraints = CA:FALSE
nsCertType = server
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
EOF


(3) CA 秘密鍵と自己署名証明書の作成
openssl genrsa -aes256 -out ~/ca/private/ca.key.pem 4096

chmod 400 ~/ca/private/ca.key.pem

openssl req -config ~/ca/openssl.cnf \
    -key ~/ca/private/ca.key.pem \
    -new -x509 -days 3650 -sha256 -extensions v3_ca \
    -out ~/ca/certs/ca.cert.pem
```

サーバー 2: サーバー証明書の作成 (例: 192.168.3.18)

```
事前準備
yum install openssl

(1) サーバー秘密鍵の作成
openssl genrsa -out server.key.pem 2048
chmod 400 server.key.pem

(2) サーバー証明書署名要求 (CSR) の作成
サーバー証明書を作成する際に、CN（Common Name）にはそのサーバーのホスト名やIPアドレスを記入します。ここでは 192.168.3.18 を使います。
openssl req -new -key server.key.pem -out server.csr.pem -subj "/CN=192.168.3.18"

(3)192.168.3.17に192.168.3.18のserver.csr.pemを送る

(4)
 CA での署名（CA サーバーで署名）
192.168.3.17 サーバーで以下のコマンドを実行して、192.168.3.18 のCSRを署名します。

openssl ca -config ~/ca/openssl.cnf \
    -extensions server_cert -days 375 -notext -md sha256 \
    -in server.csr.pem -out server.cert.pem
chmod 444 /path/to/server.cert.pem
注: server.csr.pem ファイルは 192.168.3.18 で作成され、その後、CA サーバー（192.168.3.17）で署名されます。

server.csr.pemは192.168.3.17から持ってくる時においたディレクトリを指定
ディレクトリ/root/ca/csr/を作ってserver.csr.pemをおく
```

サーバー 2: サーバー証明書のインストール (192.168.3.18)
192.168.3.18 サーバーに作成したサーバー証明書と秘密鍵を配置します。

httpなければ<br/>
yum install httpd<br/>

```
(1) サーバー証明書と秘密鍵の配置
server.cert.pem と server.key.pem を適切な場所に配置します。
192.168.3.17で作られたserver.cert.pemを192.168.3.18に送る
```

```
秘密鍵とサーバ証明書を配置するディレクトリを作る
mkdir /etc/httpd/conf/ssl.key
mkdir /etc/httpd/conf/ssl.crt

秘密鍵とサーバ証明書を移動する
mv server.key.pem /etc/httpd/conf/ssl.key
mv server.cert.pem  /etc/httpd/conf/ssl.crt

モジュールのインストール
yum install mod_ssl

場所を記載
vi /etc/httpd/conf.d/ssl.conf

Listen 443 https
<VirtualHost _default_:443>
SSLEngine on
# SSLCertificateFile /etc/pki/tls/certs/localhost.crt
SSLCertificateFile /etc/httpd/conf/ssl.crt/server.cert.pem
# SSLCertificateKeyFile /etc/pki/tls/private/localhost.key
SSLCertificateKeyFile /etc/httpd/conf/ssl.key/server.key.pem
</VirtualHost>

```

```
(2) サーバーの再起動
sudo systemctl restart httpd
これで、192.168.3.18 サーバーがSSL証明書で保護されるようになります。
```




エラー直す時
```
https設定項目
/etc/httpd/conf.d/ssl.confを変更
SSLCertificateFile /etc/pki/tls/certs/localhost.crt
#SSLCertificateKeyFile /etc/pki/tls/private/localhost.key
↓

SSLCertificateFile /etc/httpd/ssl/server.cert.pem
SSLCertificateKeyFile /etc/httpd/ssl/server.key.pem


selinuxを許可
sudo restorecon -Rv /etc/httpd/ssl/
sudo setsebool -P httpd_read_user_content 1


パーミッション所有者
chmod 600 /etc/httpd/conf/ssl.key/server.key.pem
chmod 644 /etc/httpd/conf/ssl.crt/server.cert.pem
sudo chown root:root  /etc/httpd/conf/ssl.crt/server.cert.pem  /etc/httpd/conf/ssl.key/server.key.pem

almalinuxの時
restorecon -Rv /etc/httpd/conf/ssl.key/
restorecon -Rv /etc/httpd/conf/ssl.crt/

Apache は SELinux が有効な環境（AlmaLinux / CentOS / RHEL 系）では
ファイルのパーミッションだけでなく、SELinuxコンテキストもチェック します。
作成した証明書・鍵ファイルは、
普通に cp や mv した場合、SELinux のラベルが正しく付きません。
-rw------- root root unconfined_u:object_r:default_t:s0 server.key.pem
のように default_t のままになっていたりします。
これは Apache から見て「不正なファイル扱い」です。
Apache（httpd）は SSL 読み込み時に次のポリシーでブロックします：
🚫 SELinux が “default_t の鍵ファイル” を拒否する
→ SSLCertificateFile does not exist or is empty （実際には存在するが SELinux によりアクセス拒否）
✔ ディレクトリの正しい SELinux ポリシーを読み取り
✔ 必要なファイルに正しいラベルを付け直す
結果、鍵ファイルには次が付く：
system_u:object_r:httpd_config_t:s0
証明書にも：
system_u:object_r:httpd_config_t:s0
Apache がアクセス OK と認めるラベルです。


```


エラー<br/>
Error checking x509 extension section v3_ca<br/>
openssl.cnfに[ v3_ca ] セクションを追加する<br/>
https://obsd.solutions/ja/blog/2023/05/05/libressl-error-due-to-missing-v3_ca-in-extension/

```
[ v3_ca ]
basicConstraints = critical,CA:TRUE
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer:always
```


```
コマンド
openssl ca -config /root/ca/openssl.cnf
-extensions server_cert -days 375 -notext -md sha256
-in /path/to/server.csr.pem
-out /path/to/server.cert.pem

エラー <br>
Using configuration from /root/ca/openssl.cnf
Could not open file or uri for loading CA private key from ~/ca/private/ca.key.pem: No such file or directory


 ~/ca/openssl.cnfを修正
dir               = ~/ca
↓
dir               = /root/ca
```

エラー<br/>
Error checking certificate extension config section server_cert

```
~/ca/openssl.cnfに追記
[ server_cert ]
basicConstraints = CA:FALSE
nsCertType = server
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
```

コマンド<br/>
```
sudo ss -tulpn | grep :443
httpd -M | grep ssl
dnf list installed | grep mod_ssl
ss -tulpn | grep httpd
sudo firewall-cmd --list-all
```

http許可
```
firewall-cmd --zone=public --add-service=http --permanent
```

https許可
```
firewall-cmd --zone=public --add-service=https --permanent
```

firewall再起動
```
firewall-cmd --reload
```
