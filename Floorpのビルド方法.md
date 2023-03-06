## 1. Clone
FloorpのリポジトリをCloneします。
```
git clone https://github.com/Floorp-Projects/Floorp.git
```
ビルドするだけであれば、次のようにCloneすると時間を短縮できます。
```
git clone --branch <BRANCH> --depth 1 https://github.com/Floorp-Projects/Floorp.git
```

## 2. ビルドツールのセットアップ
### Windowsの場合
* 要件
  * CPU: アーキテクチャ: x64
  * メモリ: 最低8GB、16GB以上推奨
  * ストレージ: 30GB以上の空き容量
  * OS: Windows 10 21H2以降もしくはWindows 11 21H2以降

#### Visual Studio 2022のインストール
* ワークロードタブで
  * C++によるデスクトップ開発
* 個別のコンポーネントタブで
  * MSVC v143 - VS 2022 C++ x64/x86 ビルドツール (最新)
  * Windows 10 SDK (最低でも10.0.19041.0)
  * 最新の v143 ビルドツール用 C++ ATL (x86 および x64)

#### MozillaBuildのインストール
MozillaBuildはFirefoxのビルドに必要なビルドツールです。

[こちら](https://ftp.mozilla.org/pub/mozilla/libraries/win32/)から`MozillaBuildSetup-Latest.exe`をダウンロードし、実行して、**インストール先を変えずに**インストールしてください。

#### MozillaBuildシェルの起動と追加のビルドツールのダウンロード
`C:\mozilla-build\start-shell.bat`を実行してMozillaBuildシェルを開きます。
FirefoxのビルドはこのMozillaBuildシェルから行う必要があります。
MozillaBuildシェルはmsys2ベースです。殆ど同じように使用可能です。

`cd`コマンドで**1**でCloneしたリポジトリの場所に移動してください。
Windowsのパスでいう`C:\Users\user\Documents\Floorp`はMozillaBuildシェルでは`/c/Users/user/Documents/Floorp`にあたります。
デフォルトの場所は`/c/Users/<ユーザーディレクトリ名>`です。

移動後、下記の内容を実行し、ビルドツールをダウンロードします。
```
./mach bootstrap
```
途中何か尋ねられた場合、`Please choose the version of Floorp you want to build (see note above):`の場合、`1`を選択してください。それ以外の場合は`n`を選択してください。

#### mozconfigの作成
リポジトリのルートディレクトリに下記の内容の`mozconfig`を作成してください。
```
ac_add_options --with-app-name=floorp
ac_add_options --with-app-basename=Floorp
ac_add_options --disable-maintenance-service
ac_add_options --disable-crashreporter
ac_add_options --enable-bootstrap
ac_add_options --disable-tests
ac_add_options --disable-debug
ac_add_options --disable-verify-mar
ac_add_options --enable-optimize="-O2"
ac_add_options --enable-rust-simd
ac_add_options --enable-release
ac_add_options --enable-proxy-bypass-protection
ac_add_options --enable-update-channel=release
ac_add_options --with-branding=browser/branding/official
MOZ_REQUIRE_SIGNING=
MOZ_TELEMETRY_REPORTING=
MOZ_DATA_REPORTING=
```

### Linuxの場合
* 要件
  * CPU: アーキテクチャ: x64
  * メモリ: メモリとスワップの合計で25GB以上
  * ストレージ: 30GB以上の空き容量
  * OS: 最新のUbuntu、Debian、Arch Linux

* 必要なツール
  * Python 3
  * pip

各ディストリビューションのパッケージマネージャーなどでインストールしてください。

`cd`コマンドで**1**でCloneしたリポジトリの場所に移動してください。

移動後、下記の内容を実行し、ビルドツールをダウンロードします。
```
./mach bootstrap
```
途中何か尋ねられた場合、`Please choose the version of Floorp you want to build (see note above):`の場合、`1`を選択してください。aptでパッケージをインストールするか尋ねられた場合`y`を選択してください。それ以外の場合は`n`を選択してください。

#### mozconfigの作成
リポジトリのルートディレクトリに下記の内容の`mozconfig`を作成してください。
```
ac_add_options --with-app-name=floorp
ac_add_options --with-app-basename=Floorp
ac_add_options --disable-crashreporter
ac_add_options --enable-bootstrap
ac_add_options --disable-tests
ac_add_options --disable-debug
ac_add_options --disable-verify-mar
ac_add_options --enable-optimize="-O2"
ac_add_options --enable-rust-simd
ac_add_options --enable-release
ac_add_options --enable-proxy-bypass-protection
ac_add_options --enable-update-channel=release
ac_add_options --with-branding=browser/branding/official
MOZ_REQUIRE_SIGNING=
MOZ_TELEMETRY_REPORTING=
MOZ_DATA_REPORTING=
```

## 3. ビルド
下記の内容を実行します。
```
./mach build
```

ビルドには時間がかかります。

参考までに、
```
OS: Windows 10
CPU: Intel Core i5-8250U
メモリ: 8GB

ビルド時間: 2時間半〜3時間ほど
```
```
OS: Windows 11
CPU: Intel Core i5-10400
メモリ: 32GB

ビルド時間: 35分ほど
```
```
OS: Ubuntu 22.04
CPU: Intel Core i5-8250U
メモリ: 8GB
スワップ: 22GB

ビルド時間: 1時間20分ほど
```

### 注意
Windowsで、最新のVS2022をインストールしてビルドしようとすると、ビルドに失敗する問題が発生しています。
下記の回避策を行ってください。

MozillaBuildシェルで下記の内容を実行します。
```
wget -O ~/clang15.tar.zst "https://firefox-ci-tc.services.mozilla.com/api/index/v1/task/gecko.cache.level-3.toolchains.v3.win64-clang-15.latest/artifacts/public%2Fbuild%2Fclang.tar.zst"
mkdir ~/clang-15
tar -xvf ~/clang15.tar.zst -C ~/clang-15
```

mozconfigに下記の内容を追加します。
```
export CC="C:/Users/<ユーザーディレクトリ名>/clang-15/clang/bin/clang-cl"
export CXX="C:/Users/<ユーザーディレクトリ名>/clang-15/clang/bin/clang-cl"
export HOST_CC="C:/Users/<ユーザーディレクトリ名>/clang-15/clang/bin/clang-cl"
export HOST_CXX="C:/Users/<ユーザーディレクトリ名>/clang-15/clang/bin/clang-cl"
export CFLAGS="-Wno-int-conversion"
```

## 4. 実行
ビルド完了後、下記の内容を実行するとビルドしたFloorpを実行できます。
```
./mach run
```
