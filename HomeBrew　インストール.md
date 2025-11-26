homebrewリンク<br>
https://brew.sh/ja/

### 1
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

### 2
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

### 3
phpインストール
```
サービス起動確認
launchctl list | grep -i php

インストールリスト確認
brew list | grep -i php

phpインストール
brew install php

✔︎ JSON API cask.jws.json                                                                                                                                                                 [Downloaded   15.0MB/ 15.0MB]
✔︎ JSON API formula.jws.json                                                                                                                                                              [Downloaded   31.7MB/ 31.7MB]
==> Fetching downloads for: php
✔︎ Bottle Manifest php (8.5.0)                                                                                                                                                            [Downloaded   66.1KB/ 66.1KB]
✔︎ Bottle Manifest argon2 (20190702_1)                                                                                                                                                    [Downloaded   15.6KB/ 15.6KB]
✔︎ Bottle argon2 (20190702_1)                                                                                                                                                             [Downloaded  507.0KB/507.0KB]
✔︎ Bottle Manifest m4 (1.4.20)                                                                                                                                                            [Downloaded   11.7KB/ 11.7KB]
✔︎ Bottle m4 (1.4.20)                                                                                                                                                                     [Downloaded  279.3KB/279.3KB]
✔︎ Bottle Manifest autoconf (2.72)                                                                                                                                                        [Downloaded   19.7KB/ 19.7KB]
✔︎ Bottle autoconf (2.72)                                                                                                                                                                 [Downloaded    1.1MB/  1.1MB]
✔︎ Bottle Manifest libnghttp3 (1.13.1)                                                                                                                                                    [Downloaded    7.3KB/  7.3KB]
✔︎ Bottle libnghttp3 (1.13.1)                                                                                                                                                             [Downloaded  187.4KB/187.4KB]
✔︎ Bottle Manifest libngtcp2 (1.18.0)                                                                                                                                                     [Downloaded    9.3KB/  9.3KB]
✔︎ Bottle libngtcp2 (1.18.0)                                                                                                                                                              [Downloaded  406.0KB/406.0KB]
✔︎ Bottle Manifest libssh2 (1.11.1)                                                                                                                                                       [Downloaded   11.8KB/ 11.8KB]
✔︎ Bottle libssh2 (1.11.1)                                                                                                                                                                [Downloaded  423.6KB/423.6KB]
✔︎ Bottle Manifest rtmpdump (2.4-20151223_3)                                                                                                                                              [Downloaded   15.7KB/ 15.7KB]
✔︎ Bottle rtmpdump (2.4-20151223_3)                                                                                                                                                       [Downloaded  182.2KB/182.2KB]
✔︎ Bottle Manifest lz4 (1.10.0)                                                                                                                                                           [Downloaded   13.8KB/ 13.8KB]
✔︎ Bottle Manifest xz (5.8.1)                                                                                                                                                             [Downloaded   14.5KB/ 14.5KB]
✔︎ Bottle xz (5.8.1)                                                                                                                                                                      [Downloaded  748.1KB/748.1KB]
✔︎ Bottle Manifest zstd (1.5.7)                                                                                                                                                           [Downloaded   16.2KB/ 16.2KB]
✔︎ Bottle zstd (1.5.7)                                                                                                                                                                    [Downloaded  788.5KB/788.5KB]
✔︎ Bottle Manifest curl (8.17.0)                                                                                                                                                          [Downloaded   20.8KB/ 20.8KB]
✔︎ Bottle Manifest libtool (2.5.4)                                                                                                                                                        [Downloaded   13.8KB/ 13.8KB]
✔︎ Bottle Manifest unixodbc (2.3.14)                                                                                                                                                      [Downloaded   10.2KB/ 10.2KB]
✔︎ Bottle Manifest freetds (1.5.9)                                                                                                                                                        [Downloaded   14.0KB/ 14.0KB]
✔︎ Bottle Manifest libpng (1.6.51)                                                                                                                                                        [Downloaded    8.5KB/  8.5KB]
✔︎ Bottle Manifest freetype (2.14.1_1)                                                                                                                                                    [Downloaded    9.2KB/  9.2KB]
✔︎ Bottle Manifest libunistring (1.4.1)                                                                                                                                                   [Downloaded    7.3KB/  7.3KB]
✔︎ Bottle Manifest gettext (0.26_1)                                                                                                                                                       [Downloaded   13.8KB/ 13.8KB]
✔︎ Bottle Manifest fontconfig (2.17.1)                                                                                                                                                    [Downloaded   17.3KB/ 17.3KB]
✔︎ Bottle freetype (2.14.1_1)                                                                                                                                                             [Downloaded  991.0KB/991.0KB]
✔︎ Bottle unixodbc (2.3.14)                                                                                                                                                               [Downloaded  594.6KB/594.6KB]
✔︎ Bottle libpng (1.6.51)                                                                                                                                                                 [Downloaded  458.8KB/458.8KB]
✔︎ Bottle libtool (2.5.4)                                                                                                                                                                 [Downloaded    1.1MB/  1.1MB]
✔︎ Bottle Manifest giflib (5.2.2)                                                                                                                                                         [Downloaded   10.8KB/ 10.8KB]
✔︎ Bottle Manifest highway (1.3.0)                                                                                                                                                        [Downloaded    9.7KB/  9.7KB]
✔︎ Bottle Manifest imath (3.2.2)                                                                                                                                                          [Downloaded    7.4KB/  7.4KB]
✔︎ Bottle curl (8.17.0)                                                                                                                                                                   [Downloaded    1.6MB/  1.6MB]
✔︎ Bottle Manifest libtiff (4.7.1)                                                                                                                                                        [Downloaded   12.5KB/ 12.5KB]
✔︎ Bottle lz4 (1.10.0)                                                                                                                                                                    [Downloaded  276.1KB/276.1KB]
✔︎ Bottle fontconfig (2.17.1)                                                                                                                                                             [Downloaded  400.6KB/400.6KB]
✔︎ Bottle Manifest little-cms2 (2.17)                                                                                                                                                     [Downloaded   15.1KB/ 15.1KB]
✔︎ Bottle giflib (5.2.2)                                                                                                                                                                  [Downloaded  152.9KB/152.9KB]
✔︎ Bottle Manifest libdeflate (1.25)                                                                                                                                                      [Downloaded    7.8KB/  7.8KB]
✔︎ Bottle libunistring (1.4.1)                                                                                                                                                            [Downloaded    1.9MB/  1.9MB]
✔︎ Bottle Manifest jpeg-turbo (3.1.2)                                                                                                                                                     [Downloaded   10.7KB/ 10.7KB]
✔︎ Bottle highway (1.3.0)                                                                                                                                                                 [Downloaded  897.3KB/897.3KB]
✔︎ Bottle imath (3.2.2)                                                                                                                                                                   [Downloaded  194.4KB/194.4KB]
✔︎ Bottle Manifest openjph (0.25.3)                                                                                                                                                       [Downloaded   12.2KB/ 12.2KB]
✔︎ Bottle Manifest openexr (3.4.4)                                                                                                                                                        [Downloaded   15.5KB/ 15.5KB]
✔︎ Bottle jpeg-turbo (3.1.2)                                                                                                                                                              [Downloaded    1.1MB/  1.1MB]
✔︎ Bottle libtiff (4.7.1)                                                                                                                                                                 [Downloaded    1.9MB/  1.9MB]
✔︎ Bottle Manifest webp (1.6.0)                                                                                                                                                           [Downloaded   19.5KB/ 19.5KB]
✔︎ Bottle Manifest jpeg-xl (0.11.1_3)                                                                                                                                                     [Downloaded   33.7KB/ 33.7KB]
✔︎ Bottle freetds (1.5.9)                                                                                                                                                                 [Downloaded    3.2MB/  3.2MB]
✔︎ Bottle little-cms2 (2.17)                                                                                                                                                              [Downloaded  433.1KB/433.1KB]
✔︎ Bottle libdeflate (1.25)                                                                                                                                                               [Downloaded  113.3KB/113.3KB]
✔︎ Bottle openjph (0.25.3)                                                                                                                                                                [Downloaded  158.0KB/158.0KB]
✔︎ Bottle Manifest libvmaf (3.0.0)                                                                                                                                                        [Downloaded   11.8KB/ 11.8KB]
✔︎ Bottle Manifest dav1d (1.5.2)                                                                                                                                                          [Downloaded    7.6KB/  7.6KB]
✔︎ Bottle webp (1.6.0)                                                                                                                                                                    [Downloaded  903.0KB/903.0KB]
✔︎ Bottle Manifest libavif (1.3.0)                                                                                                                                                        [Downloaded   27.8KB/ 27.8KB]
✔︎ Bottle Manifest gmp (6.3.0)                                                                                                                                                            [Downloaded   13.3KB/ 13.3KB]
✔︎ Bottle Manifest icu4c@78 (78.1)                                                                                                                                                        [Downloaded    9.7KB/  9.7KB]
✔︎ Bottle Manifest aom (3.13.1)                                                                                                                                                           [Downloaded   32.2KB/ 32.2KB]
✔︎ Bottle Manifest krb5 (1.22.1)                                                                                                                                                          [Downloaded   16.3KB/ 16.3KB]
✔︎ Bottle Manifest gd (2.3.3_6)                                                                                                                                                           [Downloaded   36.2KB/ 36.2KB]
✔︎ Bottle Manifest libpq (18.1)                                                                                                                                                           [Downloaded   16.5KB/ 16.5KB]
✔︎ Bottle libvmaf (3.0.0)                                                                                                                                                                 [Downloaded    1.1MB/  1.1MB]
✔︎ Bottle dav1d (1.5.2)                                                                                                                                                                   [Downloaded  364.6KB/364.6KB]
✔︎ Bottle libavif (1.3.0)                                                                                                                                                                 [Downloaded  317.0KB/317.0KB]
✔︎ Bottle gd (2.3.3_6)                                                                                                                                                                    [Downloaded  309.7KB/309.7KB]
✔︎ Bottle gmp (6.3.0)                                                                                                                                                                     [Downloaded    1.0MB/  1.0MB]
✔︎ Bottle Manifest libsodium (1.0.20)                                                                                                                                                     [Downloaded   10.8KB/ 10.8KB]
✔︎ Bottle Manifest libzip (1.11.4)                                                                                                                                                        [Downloaded   14.4KB/ 14.4KB]
✔︎ Bottle Manifest net-snmp (5.9.4)                                                                                                                                                       [Downloaded   16.3KB/ 16.3KB]
✔︎ Bottle Manifest oniguruma (6.9.10)                                                                                                                                                     [Downloaded   10.0KB/ 10.0KB]
✔︎ Bottle openexr (3.4.4)                                                                                                                                                                 [Downloaded    1.1MB/  1.1MB]
✔︎ Bottle krb5 (1.22.1)                                                                                                                                                                   [Downloaded    1.3MB/  1.3MB]
✔︎ Bottle libsodium (1.0.20)                                                                                                                                                              [Downloaded  307.8KB/307.8KB]
✔︎ Bottle Manifest openldap (2.6.10_1)                                                                                                                                                    [Downloaded   34.7KB/ 34.7KB]
✔︎ Bottle Manifest readline (8.3.1)                                                                                                                                                       [Downloaded   12.3KB/ 12.3KB]
✔︎ Bottle Manifest sqlite (3.51.0)                                                                                                                                                        [Downloaded   11.4KB/ 11.4KB]
✔︎ Bottle Manifest tidy-html5 (5.8.0)                                                                                                                                                     [Downloaded   14.3KB/ 14.3KB]
✔︎ Bottle libzip (1.11.4)                                                                                                                                                                 [Downloaded  145.2KB/145.2KB]
✔︎ Bottle readline (8.3.1)                                                                                                                                                                [Downloaded  758.2KB/758.2KB]
✔︎ Bottle oniguruma (6.9.10)                                                                                                                                                              [Downloaded  460.7KB/460.7KB]
✔︎ Bottle tidy-html5 (5.8.0)                                                                                                                                                              [Downloaded  838.0KB/838.0KB]
✔︎ Bottle net-snmp (5.9.4)                                                                                                                                                                [Downloaded    3.9MB/  3.9MB]
✔︎ Bottle sqlite (3.51.0)                                                                                                                                                                 [Downloaded    2.4MB/  2.4MB]
✔︎ Bottle gettext (0.26_1)                                                                                                                                                                [Downloaded    9.6MB/  9.6MB]
✔︎ Bottle aom (3.13.1)                                                                                                                                                                    [Downloaded    4.2MB/  4.2MB]
✔︎ Bottle libpq (18.1)                                                                                                                                                                    [Downloaded    7.9MB/  7.9MB]
✔︎ Bottle openldap (2.6.10_1)                                                                                                                                                             [Downloaded    3.1MB/  3.1MB]
✔︎ Bottle jpeg-xl (0.11.1_3)                                                                                                                                                              [Downloaded   13.9MB/ 13.9MB]
✔︎ Bottle php (8.5.0)                                                                                                                                                                     [Downloaded   28.2MB/ 28.2MB]
✔︎ Bottle icu4c@78 (78.1)                                                                                                                                                                 [Downloaded   32.0MB/ 32.0MB]
==> Installing dependencies for php: argon2, m4, autoconf, libnghttp3, libngtcp2, libssh2, rtmpdump, lz4, xz, zstd, curl, libtool, unixodbc, freetds, libpng, freetype, libunistring, gettext, fontconfig, jpeg-turbo, giflib, highway, imath, libtiff, little-cms2, libdeflate, openjph, openexr, webp, jpeg-xl, libvmaf, aom, dav1d, libavif, gd, gmp, icu4c@78, krb5, libpq, libsodium, libzip, net-snmp, oniguruma, openldap, readline, sqlite and tidy-html5
==> Installing php dependency: argon2
==> Pouring argon2--20190702_1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/argon2/20190702_1: 13 files, 703.6KB
==> Installing php dependency: m4
==> Pouring m4--1.4.20.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/m4/1.4.20: 14 files, 802.7KB
==> Installing php dependency: autoconf
==> Pouring autoconf--2.72.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/autoconf/2.72: 72 files, 3.8MB
==> Installing php dependency: libnghttp3
==> Pouring libnghttp3--1.13.1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libnghttp3/1.13.1: 20 files, 593.6KB
==> Installing php dependency: libngtcp2
==> Pouring libngtcp2--1.18.0.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libngtcp2/1.18.0: 21 files, 1.4MB
==> Installing php dependency: libssh2
==> Pouring libssh2--1.11.1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libssh2/1.11.1: 201 files, 1.3MB
==> Installing php dependency: rtmpdump
==> Pouring rtmpdump--2.4-20151223_3.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/rtmpdump/2.4-20151223_3: 21 files, 669.2KB
==> Installing php dependency: lz4
==> Pouring lz4--1.10.0.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/lz4/1.10.0: 24 files, 730.7KB
==> Installing php dependency: xz
==> Pouring xz--5.8.1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/xz/5.8.1: 96 files, 2.6MB
==> Installing php dependency: zstd
==> Pouring zstd--1.5.7.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/zstd/1.5.7: 32 files, 2.3MB
==> Installing php dependency: curl
==> Pouring curl--8.17.0.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/curl/8.17.0: 551 files, 4.7MB
==> Installing php dependency: libtool
==> Pouring libtool--2.5.4.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libtool/2.5.4: 76 files, 4.1MB
==> Installing php dependency: unixodbc
==> Pouring unixodbc--2.3.14.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/unixodbc/2.3.14: 48 files, 2.4MB
==> Installing php dependency: freetds
==> Pouring freetds--1.5.9.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/freetds/1.5.9: 1,420 files, 17.1MB
==> Installing php dependency: libpng
==> Pouring libpng--1.6.51.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libpng/1.6.51: 28 files, 1.4MB
==> Installing php dependency: freetype
==> Pouring freetype--2.14.1_1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/freetype/2.14.1_1: 68 files, 2.7MB
==> Installing php dependency: libunistring
==> Pouring libunistring--1.4.1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libunistring/1.4.1: 59 files, 5.8MB
==> Installing php dependency: gettext
==> Pouring gettext--0.26_1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/gettext/0.26_1: 2,428 files, 29.6MB
==> Installing php dependency: fontconfig
==> Pouring fontconfig--2.17.1.arm64_sequoia.bottle.1.tar.gz
==> Regenerating font cache, this may take a while
==> /opt/homebrew/Cellar/fontconfig/2.17.1/bin/fc-cache --force --really-force --verbose
🍺  /opt/homebrew/Cellar/fontconfig/2.17.1: 98 files, 1.6MB
==> Installing php dependency: jpeg-turbo
==> Pouring jpeg-turbo--3.1.2.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/jpeg-turbo/3.1.2: 47 files, 3.7MB
==> Installing php dependency: giflib
==> Pouring giflib--5.2.2.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/giflib/5.2.2: 20 files, 560KB
==> Installing php dependency: highway
==> Pouring highway--1.3.0.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/highway/1.3.0: 81 files, 5.6MB
==> Installing php dependency: imath
==> Pouring imath--3.2.2.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/imath/3.2.2: 50 files, 990KB
==> Installing php dependency: libtiff
==> Pouring libtiff--4.7.1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libtiff/4.7.1: 488 files, 9.0MB
==> Installing php dependency: little-cms2
==> Pouring little-cms2--2.17.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/little-cms2/2.17: 23 files, 1.5MB
==> Installing php dependency: libdeflate
==> Pouring libdeflate--1.25.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libdeflate/1.25: 17 files, 336.4KB
==> Installing php dependency: openjph
==> Pouring openjph--0.25.3.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/openjph/0.25.3: 25 files, 637.3KB
==> Installing php dependency: openexr
==> Pouring openexr--3.4.4.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/openexr/3.4.4: 212 files, 4.6MB
==> Installing php dependency: webp
==> Pouring webp--1.6.0.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/webp/1.6.0: 64 files, 2.6MB
==> Installing php dependency: jpeg-xl
==> Pouring jpeg-xl--0.11.1_3.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/jpeg-xl/0.11.1_3: 64 files, 36.1MB
==> Installing php dependency: libvmaf
==> Pouring libvmaf--3.0.0.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/libvmaf/3.0.0: 235 files, 7.5MB
==> Installing php dependency: aom
==> Pouring aom--3.13.1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/aom/3.13.1: 28 files, 10.7MB
==> Installing php dependency: dav1d
==> Pouring dav1d--1.5.2.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/dav1d/1.5.2: 16 files, 944.3KB
==> Installing php dependency: libavif
==> Pouring libavif--1.3.0.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/libavif/1.3.0: 22 files, 1MB
==> Installing php dependency: gd
==> Pouring gd--2.3.3_6.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/gd/2.3.3_6: 34 files, 1.6MB
==> Installing php dependency: gmp
==> Pouring gmp--6.3.0.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/gmp/6.3.0: 22 files, 3.4MB
==> Installing php dependency: icu4c@78
==> Pouring icu4c@78--78.1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/icu4c@78/78.1: 279 files, 87.9MB
==> Installing php dependency: krb5
==> Pouring krb5--1.22.1.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/krb5/1.22.1: 163 files, 5.9MB
==> Installing php dependency: libpq
==> Pouring libpq--18.1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libpq/18.1: 2,423 files, 35.4MB
==> Installing php dependency: libsodium
==> Pouring libsodium--1.0.20.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libsodium/1.0.20: 78 files, 904.6KB
==> Installing php dependency: libzip
==> Pouring libzip--1.11.4.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libzip/1.11.4: 161 files, 957KB
==> Installing php dependency: net-snmp
==> Pouring net-snmp--5.9.4.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/net-snmp/5.9.4: 554 files, 15.7MB
==> Installing php dependency: oniguruma
==> Pouring oniguruma--6.9.10.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/oniguruma/6.9.10: 15 files, 1.5MB
==> Installing php dependency: openldap
==> Pouring openldap--2.6.10_1.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/openldap/2.6.10_1: 342 files, 9.1MB
==> Installing php dependency: readline
==> Pouring readline--8.3.1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/readline/8.3.1: 56 files, 2.7MB
==> Installing php dependency: sqlite
==> Pouring sqlite--3.51.0.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/sqlite/3.51.0: 13 files, 5.2MB
==> Installing php dependency: tidy-html5
==> Pouring tidy-html5--5.8.0.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/tidy-html5/5.8.0: 15 files, 3.2MB
==> Installing php
==> Pouring php--8.5.0.arm64_sequoia.bottle.tar.gz
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set php_ini /opt/homebrew/etc/php/8.5/php.ini system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set php_dir /opt/homebrew/share/pear system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set doc_dir /opt/homebrew/share/pear/doc system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set ext_dir /opt/homebrew/lib/php/pecl/20250925 system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set bin_dir /opt/homebrew/opt/php/bin system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set data_dir /opt/homebrew/share/pear/data system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set cfg_dir /opt/homebrew/share/pear/cfg system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set www_dir /opt/homebrew/share/pear/htdocs system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set man_dir /opt/homebrew/share/man system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set test_dir /opt/homebrew/share/pear/test system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear config-set php_bin /opt/homebrew/opt/php/bin/php system
==> /opt/homebrew/Cellar/php/8.5.0/bin/pear update-channels
==> Caveats
The PHP Internationalization extension is now in the `php-intl` formula.

To enable PHP in Apache add the following to httpd.conf and restart Apache:
    LoadModule php_module /opt/homebrew/opt/php/lib/httpd/modules/libphp.so

    <FilesMatch \.php$>
        SetHandler application/x-httpd-php
    </FilesMatch>

Finally, check DirectoryIndex includes index.php
    DirectoryIndex index.php index.html

The php.ini and php-fpm.ini file can be found in:
    /opt/homebrew/etc/php/8.5/

To start php now and restart at login:
  brew services start php
Or, if you don't want/need a background service you can just run:
  /opt/homebrew/opt/php/sbin/php-fpm --nodaemonize
==> Summary
🍺  /opt/homebrew/Cellar/php/8.5.0: 533 files, 126.4MB
==> Running `brew cleanup php`...
Disable this behaviour by setting `HOMEBREW_NO_INSTALL_CLEANUP=1`.
Hide these hints with `HOMEBREW_NO_ENV_HINTS=1` (see `man brew`).
==> Caveats
==> php
The PHP Internationalization extension is now in the `php-intl` formula.

To enable PHP in Apache add the following to httpd.conf and restart Apache:
    LoadModule php_module /opt/homebrew/opt/php/lib/httpd/modules/libphp.so

    <FilesMatch \.php$>
        SetHandler application/x-httpd-php
    </FilesMatch>

Finally, check DirectoryIndex includes index.php
    DirectoryIndex index.php index.html

The php.ini and php-fpm.ini file can be found in:
    /opt/homebrew/etc/php/8.5/

To start php now and restart at login:
  brew services start php
Or, if you don't want/need a background service you can just run:
  /opt/homebrew/opt/php/sbin/php-fpm --nodaemonize

バージョン確認
php -v

PHP 8.5.0 (cli) (built: Nov 18 2025 08:02:20) (NTS)
Copyright (c) The PHP Group
Built by Homebrew
Zend Engine v4.5.0, Copyright (c) Zend Technologies
    with Zend OPcache v8.5.0, Copyright (c), by Zend Technologies

サービス起動
brew services start php

==> Successfully started `php` (label: homebrew.mxcl.php)

起動サービス一覧
launchctl list | grep -i php
16845	0	homebrew.mxcl.php
```

### 4
Apacheとphp連携
```
サービス起動
brew services start php

Apache の設定ファイル /opt/homebrew/etc/httpd/httpd.conf に以下を追加
※Apache から PHPを使うためにPHP-FPM のハンドラを追加している

LoadModule php_module /opt/homebrew/opt/php/lib/httpd/modules/libphp.so
<FilesMatch \.php$>
    SetHandler application/x-httpd-php
</FilesMatch>

Apache 再起動
brew services restart httpd

Stopping `httpd`... (might take a while)
==> Successfully stopped `httpd` (label: homebrew.mxcl.httpd)
==> Successfully started `httpd` (label: homebrew.mxcl.httpd)

ドキュメントルートで確認
echo "<?php phpinfo(); ?>" > /opt/homebrew/var/www/index.php

デフォルトの80でlistenしている場合
curl http://localhost/index.php
```

### その他
コマンド一覧
```
started なら PHP-FPM が起動中
brew services list       
Name  Status  User    File
httpd started amadeus ~/Library/LaunchAgents/homebrew.mxcl.httpd.plist
⭐︎php   started amadeus ~/Library/LaunchAgents/homebrew.mxcl.php.plist

ポート確認
sudo lsof -i :80

どのポートでlistenしているか確認
curl http://localhost/index.php
Listen 8080の行を確認

8080の場合
curl http://localhost:8080/index.php
```

phpでsql有効か確認
```
php -m | grep pdo
pdo_dblib
pdo_mysql
pdo_pgsql
pdo_sqlite
amadeus@AmadeusnoMacBook-Pro Wiki % 
amadeus@AmadeusnoMacBook-Pro Wiki % 
amadeus@AmadeusnoMacBook-Pro Wiki % php -m | grep mysql
mysqli
mysqlnd
pdo_mysql
amadeus@AmadeusnoMacBook-Pro Wiki % 
```


root
```
SELECT user, host, plugin FROM mysql.user;
+------------------+-----------+-----------------------+
| user             | host      | plugin                |
+------------------+-----------+-----------------------+
| mysql.infoschema | localhost | caching_sha2_password |
| mysql.session    | localhost | caching_sha2_password |
| mysql.sys        | localhost | caching_sha2_password |
| root             | localhost | caching_sha2_password |
+------------------+-----------+--------


---------------+
4 rows in set (0.00 sec)
```


ユーザ作成
```
ユーザ作成
CREATE USER 'wikiuser'@'%' IDENTIFIED WITH caching_sha2_password BY '4869Niko!';
Query OK, 0 rows affected (0.02 sec)

wiki_dbへの全アクセス許可
GRANT ALL PRIVILEGES ON wiki_db.* TO 'wikiuser'@'%';
Query OK, 0 rows affected (0.00 sec)
```

mysqlにリモートアクセス全てのIPから許可
```
mysqldセクションに追加
/etc/my.cnf

[mysqld]
bind-address = 0.0.0.0
```

今いるディレクトリをドキュメントルートとして起動
```
 php -S localhost:8000                                                     
[Thu Nov 27 04:02:02 2025] PHP 8.5.0 Development Server (http://localhost:8000) started
```
