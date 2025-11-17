ホスト名とドメイン
```
ホスト名にFQDNを設定する
FQDNはホスト名とドメイン
LAN内ならドメインはIPに紐づければ好きに設定できる
外でも使うならドメインを外のDNSに登録する必要がある
外のネットワークではDNSを握っているところに登録するにはそこに申請してドメインを登録しないと名前解決できアニ
だから金払ってドメイン登録しないとダメ
ドメインを外のDNSに登録できないといけないのでそこに金払う必要がある
DNSを立ててドメインを管理している

FQDN
mail.srv.world

ホスト名
mail

ドメイン
srv.world
```


ホスト名
```
ホスト名確認
hostnamectl
     Static hostname: (unset)                              
  Transient hostname: localhost
           Icon name: computer
          Machine ID: fefd946218754d10b561d86b523c85a5
             Boot ID: 137f90c628b1485fa7617cd0bbda6512
    Operating System: AlmaLinux 10.0 (Purple Lion)         
         CPE OS Name: cpe:/o:almalinux:almalinux:10::baseos
      OS Support End: Fri 2035-06-01
OS Support Remaining: 9y 6month 1w 5d                      
              Kernel: Linux 6.12.0-55.9.1.el10_0.aarch64
        Architecture: arm64

ホスト名設定
hostnamectl set-hostname mail.srv.world

ホスト名確認
hostnamectl
     Static hostname: mail.srv.world
           Icon name: computer
          Machine ID: fefd946218754d10b561d86b523c85a5
             Boot ID: 137f90c628b1485fa7617cd0bbda6512
    Operating System: AlmaLinux 10.0 (Purple Lion)         
         CPE OS Name: cpe:/o:almalinux:almalinux:10::baseos
      OS Support End: Fri 2035-06-01
OS Support Remaining: 9y 6month 1w 5d                      
              Kernel: Linux 6.12.0-55.9.1.el10_0.aarch64
        Architecture: arm64

IPとホスト名紐付け確認
cat /etc/hosts
# Loopback entries; do not change.
# For historical reasons, localhost precedes localhost.localdomain:
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
# See hosts(5) for proper format and other examples:
# 192.168.1.10 foo.example.org foo
# 192.168.1.13 bar.example.org bar

IPとホスト名紐付け
vi /etc/hosts

IPとホスト名紐付け確認
cat /etc/hosts
# Loopback entries; do not change.
# For historical reasons, localhost precedes localhost.localdomain:
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
# See hosts(5) for proper format and other examples:
# 192.168.1.10 foo.example.org foo
# 192.168.1.13 bar.example.org bar

192.168.56.4 mail.srv.world mail

後ろのmailはそのサーバを呼ぶための省略名
```

SMTPサーバ構築
```
Postfixインストール
yum install postfix

systemctl start postfix

送信に認証を要求するようにPostfixを設定
vi /etc/postfix/main.cf

# 95行目 : コメント解除してホスト名を指定
myhostname = mail.srv.world

# 102行目 : コメント解除してドメイン名を指定
mydomain = srv.world

# 118行目 : コメント解除
myorigin = $mydomain

# 135行目 : 変更
inet_interfaces = all

# 138行目 : IPv4 のみをリスン場合は変更
inet_protocols = ipv4

# 183行目 : 追記
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain, srv.world, srv2.world

# 283行目 : コメント解除して自ネットワークを追記
mynetworks = 127.0.0.0/8, 192.168.56.0/24

# 438行目 : コメント解除して Maildir 形式へ移行
home_mailbox = Maildir/

# 593行目 : 追記
# SMTP ソフトウェアの種類やバージョンは非表示にする
smtpd_banner = $myhostname ESMTP

# 以下 最終行へ追記
# SMTP VRFY コマンドは無効にする
disable_vrfy_command = yes

# クライアントに対して HELO コマンドを要求する
smtpd_helo_required = yes

# 1 メールのサイズを制限する
# 下例は 10M バイト
message_size_limit = 10240000

# SMTP-Auth の設定
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_sasl_local_domain = $myhostname
smtpd_recipient_restrictions = permit_mynetworks, permit_auth_destination, permit_sasl_authenticated, reject

サービス起動
systemctl start postfix
systemctl status postfix

ファイアウォール許可
firewall-cmd --add-service=smtp


必要に応じて Postfix に以下の設定を追加。
設定することで、多くのスパムメールを拒否することができる。
ただし、必要なメールを拒否することもしばしばある。
特に、接続元の SMTP サーバーの DNS の正引きと逆引きが一致しないサーバーは、企業のサーバーでもよくある。
大手弁当チェーンのネット注文で送信されてくるメールや、大手ハンバーガーチェーンのネット注文で送信されてくるメール等々は [smtpd_client_restrictions] の設定のみでも全て拒否、大手コンビニチェーンのチケットサイトから送信されるメール等々は [smtpd_helo_restrictions] で全て拒否。
よって、以下は、自身の SMTP サーバーが特定の SMTP サーバーとしかやり取りをしない等、使用方法が限定的な場合に限って設定した方がよいでしょう。

vi /etc/postfix/main.cf

# 最終行に追記
# 送信元クライアントホストの DNS の正引きと逆引きが一致しない場合は接続要求を拒否する
smtpd_client_restrictions = permit_mynetworks, reject_unknown_client_hostname, permit

# FROM に設定されている送信者アドレスのドメインが DNS 登録にない または
# FQDN で登録されていない場合は接続要求を拒否する
smtpd_sender_restrictions = permit_mynetworks, reject_unknown_sender_domain, reject_non_fqdn_sender

# HELO コマンドを受信した際に 接続元ホスト名が DNS に登録されていない または
# FQDN で登録されていない場合は接続要求を拒否する
smtpd_helo_restrictions = permit_mynetworks, reject_unknown_hostname, reject_non_fqdn_hostname, reject_invalid_hostname, permit

smtp_host_lookup = native

再起動
systemctl restart postfix
```

IMAPサーバ構築
```
yum install Dovecot

Postfix に SASL 機能が提供できるよう Dovecot を設定
vi /etc/dovecot/dovecot.conf

# 30行目 : コメント解除 (IPv4 のみリスンする場合は [::] を削除)
listen = *, ::

vi /etc/dovecot/conf.d/10-auth.conf

# 10行目 : コメント解除し変更 (プレーンテキスト認証も許可する場合)
disable_plaintext_auth = no

# 100行目 : 追記
auth_mechanisms = plain login

vi /etc/dovecot/conf.d/10-mail.conf

# 30行目 : コメント解除して追記
mail_location = maildir:~/Maildir

vi /etc/dovecot/conf.d/10-master.conf

# 107-109行目 : コメント解除して追記
  # Postfix smtp-auth
  unix_listener /var/spool/postfix/private/auth {
    mode = 0666
    user = postfix
    group = postfix
  }

vi /etc/dovecot/conf.d/10-ssl.conf
# 8行目 : 変更（SSL を必須とはしない)
ssl = yes

サービス起動
systemctl start dovecot

ファイアウォール許可
firewall-cmd --add-service={pop3,imap}
```

メールユーザアカウント登録
```
# メールクライアントインストール
yum install mailx

# メールボックスは Maildir を参照するよう設定
echo 'export MAIL=$HOME/Maildir' >> /etc/profile.d/mail.sh

# ユーザー [cent] を追加
useradd cent
passwd cent
```

追加したユーザーアカウントでログインし、メールの送信テスト
```
# 自身にテストメール送信 [mail (ユーザー名)@(ホスト名)]
mail cent@localhost
# 件名
Subject: Test Mail#1
# 本文
This is the first mail.

# 本文を終了する場合はピリオド (.) を入力して Enter
Ctrl Dで送信
件名入力の後下でたらエンター押して本文入力
To: cent@localhost

メール確認
su - cent
mail
みたいメールの数字1や2を押して本文確認
終了はq
```

VMをコピー

クライアント
```
postfixの設定のドメインの部分を1つ目のVMと同じならないよう変更
vi /etc/postfix/main.cf

myhostname = mail.srv2.world
mydomain = srv2.world

postfix再起動
systemctl restart --now postfix

ドメインの設定
メールサーバにも名前解決できるように設定
vi /etc/hosts

192.168.56.5 srv.world
192.168.56.6 srv2.world

サーバからクライアントへメール送信
mail cent@srv2.world

クラインとからサーバへメール送信
mail cent@srv.world

どっちにもメールソフト入れているので両方ともサーバではある
```

メール届かない時
```
 mailq
-Queue ID-  --Size-- ----Arrival Time---- -Sender/Recipient-------
3F8A320534E3     329 Mon Nov 17 16:10:20  root@srv2.world
             (connect to ns.srv.world[180.43.145.38]:25: Connection timed out)
                                         cent@srv.world

C41E220534EC     319 Mon Nov 17 16:11:46  root@srv2.world
             (connect to ns.srv.world[180.43.145.38]:25: Connection timed out)
                                         cent@srv.world

-- 0 Kbytes in 2 Requests.

(connect to ns.srv.world[180.43.145.38]:25: Connection timed out)
Postfix は cent@srv.world を外部メールとして扱おうとしている
宛先が FQDN なので、自分の mydestination に含まれていないと、Postfix は 外部配送 を試みます
今の設定では Postfix が srv.world を自分宛として認識していない ため、外部に接続しようとしてタイムアウトしています

main.cf の mydestination 設定を確認

vi /etc/postfix/main.cf
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain

mydestination = $myhostname, localhost.$mydomain, localhost, &mydomainの&mydomain$mydomainに修正

mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain, srv.world, srv2.world
ドメインも直接追加
srv.world, srv2.worldを$mydomainに入れれば直接書かなくてもいい

postfix再読み込み
postfix reload

メールキューをフラッシュ
postqueue -f

送った先で届いているか確認
su - cent
mail
```

キュー削除
```
postsuper -d ALL
```

q送信
```
postqueue -f
```

ログ確認
```
tail -f /var/log/maillog
```

dig
```
yum install -y bind-utils

dig srv.world mx
```

dns参照先
```
メールサーバ
クライアントサーバを逆引き
dig srv2.world mx

; <<>> DiG 9.18.33 <<>> srv2.world mx
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 4909
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;srv2.world.			IN	MX

;; AUTHORITY SECTION:
world.			1219	IN	SOA	v0n0.nic.world. hostmaster.donuts.email. 1763374189 7200 900 1209600 3600　

;; Query time: 9 msec
;; SERVER: 8.8.8.8#53(8.8.8.8) (UDP)
;; WHEN: Mon Nov 17 19:27:12 JST 2025
;; MSG SIZE  rcvd: 107



クライアントサーバ
メールサーバを逆引き
dig srv.world mx

; <<>> DiG 9.18.33 <<>> srv.world mx
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 25227
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;srv.world.			IN	MX

;; ANSWER SECTION:
srv.world.		9885	IN	MX	10 ns.srv.world.

;; Query time: 19 msec
;; SERVER: 8.8.8.8#53(8.8.8.8) (UDP)
;; WHEN: Mon Nov 17 19:25:35 JST 2025
;; MSG SIZE  rcvd: 57
```


```
vm1
grep -i mydestination /etc/postfix/main.cf
# The mydestination parameter specifies the list of domains that this
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
#mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
#mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain,
# to $mydestination, $inet_interfaces or $proxy_interfaces.
# - You define $mydestination domain recipients in files other than
#   For example, you define $mydestination domain recipients in    
# response code when a recipient domain matches $mydestination or
# - destinations that match $mydestination
# for unknown recipients.  By default, mail for unknown@$mydestination,
[root@mail ~]# 
[root@mail ~]#  grep -i mydomain /etc/postfix/main.cf
# The mydomain parameter specifies the local internet domain name.
# $mydomain is used as a default value for many other configuration
mydomain = srv.world
# machines, you should (1) change this to $mydomain and (2) set up
myorigin = $mydomain
# The default is $myhostname + localhost.$mydomain + localhost.  On
# a mail domain gateway, you should also include $mydomain.
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
#mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
#mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain,
#	mail.$mydomain, www.$mydomain, ftp.$mydomain
#relayhost = $mydomain
[root@mail ~]# 
[root@mail ~]# cat /etc/resolv.conf 
nameserver 8.8.8.8

vm2
grep -i mydestination /etc/postfix/main.cf
# The mydestination parameter specifies the list of domains that this
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
#mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
#mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain,
# to $mydestination, $inet_interfaces or $proxy_interfaces.
# - You define $mydestination domain recipients in files other than
#   For example, you define $mydestination domain recipients in    
# response code when a recipient domain matches $mydestination or
# - destinations that match $mydestination
# for unknown recipients.  By default, mail for unknown@$mydestination,
[root@mail ~]# 
[root@mail ~]# grep -i mydomain /etc/postfix/main.cf
# The mydomain parameter specifies the local internet domain name.
# $mydomain is used as a default value for many other configuration
mydomain = srv2.world
# machines, you should (1) change this to $mydomain and (2) set up
myorigin = $mydomain
# The default is $myhostname + localhost.$mydomain + localhost.  On
# a mail domain gateway, you should also include $mydomain.
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
#mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
#mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain,
#	mail.$mydomain, www.$mydomain, ftp.$mydomain
#relayhost = $mydomain
[root@mail ~]# 
[root@mail ~]# cat /etc/resolv.conf 
# Generated by NetworkManager
#search srv2.world
nameserver 8.8.8.8
[root@mail ~]# 
```

経路決める順番
```
vm1
cat /etc/nsswitch.conf
# Generated by authselect
# Do not modify this file manually, use authselect instead. Any user changes will be overwritten.
# You can stop authselect from managing your configuration by calling 'authselect opt-out'.
# See authselect(8) for more details.

# In order of likelihood of use to accelerate lookup.
passwd:     files systemd
shadow:     files
group:      files [SUCCESS=merge] systemd
hosts:      files  dns myhostname
services:   files
netgroup:   files
automount:  files

aliases:    files
ethers:     files
gshadow:    files
networks:   files dns
protocols:  files
publickey:  files
rpc:        files

vm2
cat /etc/nsswitch.conf
# Generated by authselect
# Do not modify this file manually, use authselect instead. Any user changes will be overwritten.
# You can stop authselect from managing your configuration by calling 'authselect opt-out'.
# See authselect(8) for more details.

# In order of likelihood of use to accelerate lookup.
passwd:     files systemd
shadow:     files
group:      files [SUCCESS=merge] systemd
hosts:      files  dns myhostname
services:   files
netgroup:   files
automount:  files

aliases:    files
ethers:     files
gshadow:    files
networks:   files dns
protocols:  files
publickey:  files
rpc:        files
```

dnsに参照しないようにするにはこうする
```
# Loopback entries; do not change.
# For historical reasons, localhost precedes localhost.localdomain:
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
# See hosts(5) for proper format and other examples:
# 192.168.1.10 foo.example.org foo
# 192.168.1.13 bar.example.org bar

192.168.56.5 srv.world mail.srv.world ns.srv.world  # ここ
192.168.56.6 srv2.world
```

https://www.server-world.info/query?os=CentOS_Stream_8&p=mail&f=1
https://qiita.com/sonarAIT/items/0576fadfa86534bd773e