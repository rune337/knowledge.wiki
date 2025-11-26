
https://brew.sh/ja/

homebrewインストール
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

==> Checking for `sudo` access (which may request your password)...
Password:
==> This script will install:
/opt/homebrew/bin/brew
/opt/homebrew/share/doc/homebrew
/opt/homebrew/share/man/man1/brew.1
/opt/homebrew/share/zsh/site-functions/_brew
/opt/homebrew/etc/bash_completion.d/brew
/opt/homebrew
/etc/paths.d/homebrew
==> The following new directories will be created:
/opt/homebrew/bin
/opt/homebrew/etc
/opt/homebrew/include
/opt/homebrew/lib
/opt/homebrew/sbin
/opt/homebrew/share
/opt/homebrew/var
/opt/homebrew/opt
/opt/homebrew/share/zsh
/opt/homebrew/share/zsh/site-functions
/opt/homebrew/var/homebrew
/opt/homebrew/var/homebrew/linked
/opt/homebrew/Cellar
/opt/homebrew/Caskroom
/opt/homebrew/Frameworks

Press RETURN/ENTER to continue or any other key to abort:
==> /usr/bin/sudo /usr/bin/install -d -o root -g wheel -m 0755 /opt/homebrew
==> /usr/bin/sudo /bin/mkdir -p /opt/homebrew/bin /opt/homebrew/etc /opt/homebrew/include /opt/homebrew/lib /opt/homebrew/sbin /opt/homebrew/share /opt/homebrew/var /opt/homebrew/opt /opt/homebrew/share/zsh /opt/homebrew/share/zsh/site-functions /opt/homebrew/var/homebrew /opt/homebrew/var/homebrew/linked /opt/homebrew/Cellar /opt/homebrew/Caskroom /opt/homebrew/Frameworks
==> /usr/bin/sudo /bin/chmod ug=rwx /opt/homebrew/bin /opt/homebrew/etc /opt/homebrew/include /opt/homebrew/lib /opt/homebrew/sbin /opt/homebrew/share /opt/homebrew/var /opt/homebrew/opt /opt/homebrew/share/zsh /opt/homebrew/share/zsh/site-functions /opt/homebrew/var/homebrew /opt/homebrew/var/homebrew/linked /opt/homebrew/Cellar /opt/homebrew/Caskroom /opt/homebrew/Frameworks
==> /usr/bin/sudo /bin/chmod go-w /opt/homebrew/share/zsh /opt/homebrew/share/zsh/site-functions
==> /usr/bin/sudo /usr/sbin/chown amadeus /opt/homebrew/bin /opt/homebrew/etc /opt/homebrew/include /opt/homebrew/lib /opt/homebrew/sbin /opt/homebrew/share /opt/homebrew/var /opt/homebrew/opt /opt/homebrew/share/zsh /opt/homebrew/share/zsh/site-functions /opt/homebrew/var/homebrew /opt/homebrew/var/homebrew/linked /opt/homebrew/Cellar /opt/homebrew/Caskroom /opt/homebrew/Frameworks
==> /usr/bin/sudo /usr/bin/chgrp admin /opt/homebrew/bin /opt/homebrew/etc /opt/homebrew/include /opt/homebrew/lib /opt/homebrew/sbin /opt/homebrew/share /opt/homebrew/var /opt/homebrew/opt /opt/homebrew/share/zsh /opt/homebrew/share/zsh/site-functions /opt/homebrew/var/homebrew /opt/homebrew/var/homebrew/linked /opt/homebrew/Cellar /opt/homebrew/Caskroom /opt/homebrew/Frameworks
==> /usr/bin/sudo /usr/sbin/chown -R amadeus:admin /opt/homebrew
==> Downloading and installing Homebrew...
remote: Enumerating objects: 316019, done.
remote: Counting objects: 100% (723/723), done.
remote: Compressing objects: 100% (330/330), done.

remote: Total 316019 (delta 572), reused 437 (delta 393), pack-reused 315296 (from 5)
remote: Enumerating objects: 55, done.
remote: Counting objects: 100% (33/33), done.
remote: Total 55 (delta 33), reused 33 (delta 33), pack-reused 22 (from 1)
==> /usr/bin/sudo /bin/mkdir -p /etc/paths.d
==> /usr/bin/sudo tee /etc/paths.d/homebrew
/opt/homebrew/bin
==> /usr/bin/sudo /usr/sbin/chown root:wheel /etc/paths.d/homebrew
==> /usr/bin/sudo /bin/chmod a+r /etc/paths.d/homebrew
==> Updating Homebrew...
==> Downloading https://ghcr.io/v2/homebrew/core/portable-ruby/blobs/sha256:c6946ba2c387b47934e77c352c2056489421003ec7ddb2abf246cef2168ec140
######################################################################### 100.0%
==> Pouring portable-ruby-3.4.7.arm64_big_sur.bottle.tar.gz
==> Installation successful!

==> Homebrew has enabled anonymous aggregate formulae and cask analytics.
Read the analytics documentation (and how to opt-out) here:
  https://docs.brew.sh/Analytics
No analytics data has been sent yet (nor will any be during this install run).

==> Homebrew is run entirely by unpaid volunteers. Please consider donating:
  https://github.com/Homebrew/brew#donations

==> Next steps:
- Run these commands in your terminal to add Homebrew to your PATH:
    echo >> /Users/amadeus/.zprofile
    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/amadeus/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)"
- Run brew help to get started
- Further documentation:
    https://docs.brew.sh



意味
1. インストール先
Homebrew の実行ファイル： /opt/homebrew/bin/brew
マニュアル・ドキュメント・補完ファイル：
/opt/homebrew/share/doc/homebrew
/opt/homebrew/share/man/man1/brew.1
/opt/homebrew/share/zsh/site-functions/_brew
/opt/homebrew/etc/bash_completion.d/brew
その他ディレクトリ：
/opt/homebrew/etc, /opt/homebrew/include, /opt/homebrew/lib など

2. 新規作成ディレクトリ
/opt/homebrew/bin
/opt/homebrew/etc
/opt/homebrew/include
/opt/homebrew/lib
/opt/homebrew/sbin
/opt/homebrew/share
/opt/homebrew/var
/opt/homebrew/opt
/opt/homebrew/share/zsh
/opt/homebrew/share/zsh/site-functions
/opt/homebrew/var/homebrew
/opt/homebrew/var/homebrew/linked
/opt/homebrew/Cellar
/opt/homebrew/Caskroom
/opt/homebrew/Frameworks
```


パスを通す
```
echo >> /Users/amadeus/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/amadeus/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

意味
echo >> /Users/amadeus/.zprofile
echo は通常「文字列を表示」するコマンドですが、何も指定していないので 空行を出力。
>> /Users/amadeus/.zprofile はその出力を .zprofile の末尾に追加する、という意味。
結果：/Users/amadeus/.zprofile の末尾に 空行 を追加するだけ。
理由：後で追加する行が前の行とくっつかないようにするため。

echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/amadeus/.zprofile
.zprofile は Zsh がログイン時に読み込む設定ファイル。
ここで追加するのは：eval "$(/opt/homebrew/bin/brew shellenv)"
>> でファイルの末尾に追記している。
つまり、今後ターミナルを開くたびに Homebrew の環境設定を自動で読み込むようにしている。

eval "$(/opt/homebrew/bin/brew shellenv)"
これは追加した設定を 今のターミナルセッションでも有効にするコマンド。
brew shellenv は Homebrew が必要とする環境変数（PATH など）を出力する。
eval "$( ... )" でその出力を シェルで実行して環境に反映する。

まとめ
1行目：空行を追加（見た目・安全のため）
2行目：今後ターミナルを開くときに Homebrew の PATH を自動で設定
3行目：今すぐ PATH を反映して brew コマンドが使えるようにする
```

サービス確認
```
サービスリスト表示
launchctl list | grep -i httpd

httpdインストール
brew install httpd

==> Fetching downloads for: httpd
✔︎ Bottle Manifest httpd (2.4.65_1)                                                                                                                                                       [Downloaded   24.6KB/ 24.6KB]
✔︎ Bottle Manifest apr-util (1.6.3_1)                                                                                                                                                     [Downloaded   18.7KB/ 18.7KB]
✔︎ Bottle Manifest brotli (1.2.0)                                                                                                                                                         [Downloaded    8.0KB/  8.0KB]
✔︎ Bottle Manifest libnghttp2 (1.68.0)                                                                                                                                                    [Downloaded    7.3KB/  7.3KB]
✔︎ Bottle Manifest pcre2 (10.47)                                                                                                                                                          [Downloaded   10.4KB/ 10.4KB]
✔︎ Bottle apr-util (1.6.3_1)                                                                                                                                                              [Downloaded  250.7KB/250.7KB]
✔︎ Bottle brotli (1.2.0)                                                                                                                                                                  [Downloaded  793.9KB/793.9KB]
✔︎ Bottle libnghttp2 (1.68.0)                                                                                                                                                             [Downloaded  220.8KB/220.8KB]
✔︎ Bottle pcre2 (10.47)                                                                                                                                                                   [Downloaded    2.4MB/  2.4MB]
✔︎ Bottle httpd (2.4.65_1)                                                                                                                                                                [Downloaded    7.6MB/  7.6MB]
==> Installing dependencies for httpd: apr-util, brotli, libnghttp2 and pcre2
==> Installing httpd dependency: apr-util
==> Pouring apr-util--1.6.3_1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/apr-util/1.6.3_1: 55 files, 937.3KB
==> Installing httpd dependency: brotli
==> Pouring brotli--1.2.0.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/brotli/1.2.0: 33 files, 1.9MB
==> Installing httpd dependency: libnghttp2
==> Pouring libnghttp2--1.68.0.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libnghttp2/1.68.0: 14 files, 788.7KB
==> Installing httpd dependency: pcre2
==> Pouring pcre2--10.47.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/pcre2/10.47: 244 files, 7.3MB
==> Installing httpd
==> Pouring httpd--2.4.65_1.arm64_sequoia.bottle.1.tar.gz
==> Caveats
DocumentRoot is /opt/homebrew/var/www.

The default ports have been set in /opt/homebrew/etc/httpd/httpd.conf to 8080 and in
/opt/homebrew/etc/httpd/extra/httpd-ssl.conf to 8443 so that httpd can run without sudo.

To start httpd now and restart at login:
  brew services start httpd
Or, if you don't want/need a background service you can just run:
  /opt/homebrew/opt/httpd/bin/httpd -D FOREGROUND
==> Summary
🍺  /opt/homebrew/Cellar/httpd/2.4.65_1: 1,662 files, 33.7MB
==> Running `brew cleanup httpd`...
Disable this behaviour by setting `HOMEBREW_NO_INSTALL_CLEANUP=1`.
Hide these hints with `HOMEBREW_NO_ENV_HINTS=1` (see `man brew`).
==> Caveats
==> httpd
DocumentRoot is /opt/homebrew/var/www.

The default ports have been set in /opt/homebrew/etc/httpd/httpd.conf to 8080 and in
/opt/homebrew/etc/httpd/extra/httpd-ssl.conf to 8443 so that httpd can run without sudo.

To start httpd now and restart at login:
  brew services start httpd
Or, if you don't want/need a background service you can just run:
  /opt/homebrew/opt/httpd/bin/httpd -D FOREGROUND

リスト表示
brew list
==> Formulae
apr		apr-util	brotli		ca-certificates	httpd		libnghttp2	openssl@3	pcre2

==> Casks

見やすく表示
brew list | tr ' ' '\n'
apr
apr-util
brotli
ca-certificates
httpd
libnghttp2
openssl@3
pcre2

brew services start httpd
==> Successfully started `httpd` (label: homebrew.mxcl.httpd)

起動サービス確認
launchctl list | grep -i httpd
```