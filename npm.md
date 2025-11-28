```
node -v
zsh: command not found: node

npm -v
zsh: command not found: npm

brew install node
==> Auto-updating Homebrew...
Adjust how often this is run with `$HOMEBREW_AUTO_UPDATE_SECS` or disable with
`$HOMEBREW_NO_AUTO_UPDATE=1`. Hide these hints with `$HOMEBREW_NO_ENV_HINTS=1` (see `man brew`).
==> Homebrew collects anonymous analytics.
Read the analytics documentation (and how to opt-out) here:
  https://docs.brew.sh/Analytics
No analytics have been recorded yet (nor will be during this `brew` run).

==> Homebrew is run entirely by unpaid volunteers. Please consider donating:
  https://github.com/Homebrew/brew#donations

==> Auto-updated Homebrew!
Updated 2 taps (homebrew/core and homebrew/cask).
==> New Formulae
auto-editor: Efficient media analysis and rendering
gitlogue: Cinematic Git commit replay tool
thorvg: Lightweight portable library used for drawing vector-based scenes and animations

==> Fetching downloads for: node
✔︎ Bottle Manifest node (25.2.1)                                                                                                                                                          [Downloaded   24.0KB/ 24.0KB]
✔︎ Bottle Manifest c-ares (1.34.5)                                                                                                                                                        [Downloaded    9.8KB/  9.8KB]
✔︎ Bottle Manifest libuv (1.51.0)                                                                                                                                                         [Downloaded    9.6KB/  9.6KB]
✔︎ Bottle Manifest simdjson (4.2.2)                                                                                                                                                       [Downloaded    7.4KB/  7.4KB]
✔︎ Bottle Manifest uvwasi (0.0.23)                                                                                                                                                        [Downloaded    8.3KB/  8.3KB]
✔︎ Bottle c-ares (1.34.5)                                                                                                                                                                 [Downloaded  303.5KB/303.5KB]
✔︎ Bottle simdjson (4.2.2)                                                                                                                                                                [Downloaded    1.2MB/  1.2MB]
✔︎ Bottle uvwasi (0.0.23)                                                                                                                                                                 [Downloaded   70.1KB/ 70.1KB]
✔︎ Bottle libuv (1.51.0)                                                                                                                                                                  [Downloaded  369.5KB/369.5KB]
✔︎ Bottle node (25.2.1)                                                                                                                                                                   [Downloaded   20.2MB/ 20.2MB]
==> Installing dependencies for node: c-ares, libuv, simdjson and uvwasi
==> Installing node dependency: c-ares
==> Pouring c-ares--1.34.5.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/c-ares/1.34.5: 176 files, 1MB
==> Installing node dependency: libuv
==> Pouring libuv--1.51.0.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/libuv/1.51.0: 34 files, 1.3MB
==> Installing node dependency: simdjson
==> Pouring simdjson--4.2.2.arm64_sequoia.bottle.2.tar.gz
🍺  /opt/homebrew/Cellar/simdjson/4.2.2: 19 files, 6.6MB
==> Installing node dependency: uvwasi
==> Pouring uvwasi--0.0.23.arm64_sequoia.bottle.1.tar.gz
🍺  /opt/homebrew/Cellar/uvwasi/0.0.23: 15 files, 289.4KB
==> Installing node
==> Pouring node--25.2.1.arm64_sequoia.bottle.tar.gz
🍺  /opt/homebrew/Cellar/node/25.2.1: 2,269 files, 81.7MB
==> Running `brew cleanup node`...
Disable this behaviour by setting `HOMEBREW_NO_INSTALL_CLEANUP=1`.
Hide these hints with `HOMEBREW_NO_ENV_HINTS=1` (see `man brew`).
==> Caveats
zsh completions have been installed to:
  /opt/homebrew/share/zsh/site-functions

###ここまで準備

Quill のビルド（ローカル版）
ターミナルで Quill のディレクトリに移動：
cd ~/Downloads/quill-main/packages/quill

依存パッケージをインストール：
npm install
npm warn deprecated highlight.js@9.18.5: Support has ended for 9.x series. Upgrade to @latest
npm warn deprecated domexception@4.0.0: Use your platform's native DOMException instead
npm warn deprecated abab@2.0.6: Use your platform's native atob() and btoa() methods instead

changed 966 packages, and audited 969 packages in 7s

202 packages are looking for funding
  run `npm fund` for details

26 vulnerabilities (6 low, 8 moderate, 11 high, 1 critical)

To address issues that do not require attention, run:
  npm audit fix

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.
npmインストール完了
次にbuild

buildする
cd packages/quill

npm run build   
> quill@2.0.3 build
> ./scripts/build production

Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
Successfully compiled 64 files with Babel (463ms).
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
8 assets
747 modules
webpack 5.90.3 compiled successfully in 2289 ms

distがある
ls
babel.config.cjs	LICENSE			package.json		README.md		src			tsconfig.json		webpack.config.cjs
⭐︎dist			node_modules		playwright.config.ts	scripts			test			webpack.common.cjs

cd dist 

ls
assets		core		core.js		dist		LICENSE		package.json	quill.js	README.md	types.d.js	ui
blots		core.d.ts	core.js.map	formats		modules		quill.d.ts	quill.js.map	themes		types.d.js.map

cd dist

ls
quill.bubble.css		quill.core.css			quill.core.js			quill.core.js.map		quill.js.LICENSE.txt		quill.snow.css⭐︎
quill.bubble.css.map		quill.core.css.map		quill.core.js.LICENSE.txt	quill.js⭐︎			quill.js.map			quill.snow.css.map

pwd
/Users/amadeus/Downloads/quill-main/packages/quill/dist/dist

cp quill.js /opt/homebrew/var/www/Wiki/quill

cp quill.snow.css /opt/homebrew/var/www/Wiki/quill
```

npmインストールエラー
```
npm install
⠏
npm error Exit handler never called!
npm error This is an error with npm itself. Please report this error at:
npm error   <https://github.com/npm/cli/issues>
npm error A complete log of this run can be found in: /Users/amadeus/.npm/_logs/2025-11-28T10_16_35_474Z-debug-0.log

npm cache clean --force
npm warn using --force Recommended protections disabled.

node -v
v25.2.1

npm -v
11.6.2

20と10のバージョンに対応しているのでそのバージョンをインストールして使えるようにする
brew install nvm
==> Fetching downloads for: nvm
✔︎ Bottle Manifest nvm (0.40.3)                                                                                                                                                           [Downloaded    2.0KB/  2.0KB]
✔︎ Bottle nvm (0.40.3)                                                                                                                                                                    [Downloaded   52.7KB/ 52.7KB]
==> Pouring nvm--0.40.3.all.bottle.tar.gz
==> Caveats
Please note that upstream has asked us to make explicit managing
nvm via Homebrew is unsupported by them and you should check any
problems against the standard nvm install method prior to reporting.

You should create NVM's working directory if it doesn't exist:
  mkdir ~/.nvm

Add the following to your shell profile e.g. ~/.profile or ~/.zshrc:
  export NVM_DIR="$HOME/.nvm"
  [ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"  # This loads nvm
  [ -s "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm"  # This loads nvm bash_completion

You can set $NVM_DIR to any location, but leaving it unchanged from
/opt/homebrew/Cellar/nvm/0.40.3 will destroy any nvm-installed Node installations
upon upgrade/reinstall.

Type `nvm help` for further information.
==> Summary
🍺  /opt/homebrew/Cellar/nvm/0.40.3: 10 files, 211.7KB
==> Running `brew cleanup nvm`...
Disable this behaviour by setting `HOMEBREW_NO_INSTALL_CLEANUP=1`.
Hide these hints with `HOMEBREW_NO_ENV_HINTS=1` (see `man brew`).

mkdir ~/.nvm
#

export NVM_DIR="$HOME/.nvm"
#

 source $(brew --prefix nvm)/nvm.sh
#

nvm install 20
Downloading and installing node v20.19.6...
Downloading https://nodejs.org/dist/v20.19.6/node-v20.19.6-darwin-arm64.tar.xz...
############################################################################################################################################################################################################### 100.0%
Computing checksum with sha256sum
Checksums matched!
Now using node v20.19.6 (npm v10.8.2)
Creating default alias: default -> 20 (-> v20.19.6)

nvm use 20
Now using node v20.19.6 (npm v10.8.2)

node -v
v20.19.6

npm -v
10.8.2

ここまでしたらnpm install
```

buldエラー
```
npm run build

> quill@2.0.3 build
> ./scripts/build production

../../node_modules/webpack/types.d.ts:13421:15 - error TS2417: Class static side 'typeof WebpackError' incorrectly extends base class static side '{ readonly prototype: Error; captureStackTrace(targetObject: object, constructorOpt?: Function | undefined): void; prepareStackTrace(err: Error, stackTraces: CallSite[]): any; stackTraceLimit: number; }'.
  Types of property 'prepareStackTrace' are incompatible.
    Type '((err: Error, stackTraces: CallSite[]) => any) | undefined' is not assignable to type '(err: Error, stackTraces: CallSite[]) => any'.
      Type 'undefined' is not assignable to type '(err: Error, stackTraces: CallSite[]) => any'.

13421 declare class WebpackError extends Error {
                    ~~~~~~~~~~~~


Found 1 error in ../../node_modules/webpack/types.d.ts:13421

npm error Lifecycle script `build` failed with error:
npm error code 2
npm error path /Users/amadeus/Downloads/quill-main/packages/quill
npm error workspace quill@2.0.3
npm error location /Users/amadeus/Downloads/quill-main/packages/quill
npm error command failed
npm error command sh -c ./scripts/build production

インストールツールのバージョンを下げる
nvm install 18
Downloading and installing node v18.20.8...
Downloading https://nodejs.org/dist/v18.20.8/node-v18.20.8-darwin-arm64.tar.xz...
############################################################################################################################################################################################################### 100.0%
Computing checksum with sha256sum
Checksums matched!
Now using node v18.20.8 (npm v10.8.2)

nvm use 18
Now using node v18.20.8 (npm v10.8.2)

node -v
v18.20.8

npm -v
10.8.2

クリーンインストール
node_modules削除
rm -rf node_modules package-lock.json
#

npmキャッシュクリア
npm cache clean --force
npm warn using --force Recommended protections disabled.

これでもダメなのでエラーを無視するようにする

Downloads/quill-main/packages/quill/tsconfig.json
{
  "ts-node": {
    "compilerOptions": {
      "esModuleInterop": true
    }
  },
  "compilerOptions": {
    "outDir": "./dist",
    "allowSyntheticDefaultImports": true,
    "target": "ES2021",
    "sourceMap": true,
    "resolveJsonModule": true,
    "declaration": false,
    "module": "ES2020",
    "moduleResolution": "bundler",
    "strictNullChecks": true,
    "noImplicitAny": true,
    "noUnusedLocals": true
  },
  "include": ["src/**/*", "test/**/*"]
}
↓
{
  "ts-node": {
    "compilerOptions": {
      "esModuleInterop": true
    }
  },
  "compilerOptions": {
    "outDir": "./dist",
    "allowSyntheticDefaultImports": true,
    "target": "ES2021",
    "sourceMap": true,
    "resolveJsonModule": true,
    "declaration": false,
    "module": "ES2020",
    "moduleResolution": "bundler",
    "strictNullChecks": true,
    "noImplicitAny": true,
    "noUnusedLocals": true,
    "skipLibCheck": true☆
  },
  "include": ["src/**/*", "test/**/*"]
}

うまくいく
npm run build   

> quill@2.0.3 build
> ./scripts/build production

Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
Successfully compiled 64 files with Babel (463ms).
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
8 assets
747 modules
webpack 5.90.3 compiled successfully in 2289 ms
       
```
