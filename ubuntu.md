# ubuntu 2404でのビルド

参考までにubuntu 2404 LTSでDAQ-Middlewareをソースから
コンパイルする方法を書いてみます。

## 前提

ubuntu 2404 LTSをふつうにインストールしてデスクトップとして
使える状態になっているところからスタートします。

## OpenRTM-aistのインストール

以下のパッケージをインストールします。

- build-essential
- cmake
- uuid-dev
- pkg-config
- omniorb
- omniidl
- omniorb-nameserver
- libomniorb4-dev
- libboost-dev
- libboost-filesystem-dev

コマンド:

```
apt install uild-essential cmake uuid-dev pkg-config omniorb omniidl omniorb-nameserver libomniorb4-dev libboost-dev libboost-filesystem-dev
```

omniorb-nameserverが自動起動するようにセットされるので
とめておきます:

```console
root$ systemctl stop omniorb-namerserver
root$ systemctl disable omniorb-nameserver
```

curlが入っていないのでインストールしておきます:
```console
$ sudo apt install curl
```

curlを使ってOpenRTM-aistのソースコードを取得します:
```console
$ curl -LOJ https://github.com/OpenRTM/OpenRTM-aist/archive/refs/tags/v2.0.2.tar.gz
```

OpenRTM-aist-2.0.2.tar.gzというファイル名でダウンロードされますので
展開します。

```console
$ tar xf OpenRTM-aist-2.0.2.tar.gz
$ cd OpenRTM-aist-2.0.2
$ cmake -S . -B build
$ cd build
$ make -j $(nproc)
```

最後の``make -j $(nproc)``では全CPUコアを使ってコンパイルを
実行します。コンパイルに参加するCPU数を2個にしたい場合は
``make -j 2``としてください。

できあがったら次のコマンドでインストールします:
```console
$ sudo make install
```

``/usr/local``以下にインストールされます。

以下の修正をします。

- ``/usr/local/bin/rtm2-config``のrtm_libsの行で
  ``dl rt Threads::Threads``となっているところを
  ``-ldl -lrt``と修正し、さらに``-lrtmCamera -lrtmManipulator``を削除します。

- ``/usr/local/bin/rtm2-skelwrapper``の1行目が
  ``/usr/bin/env python``となっているのを``/usr/bin/env python3``と``3``を追加します。

## DAQ-Middlewareのインストール

以下のパッケージをインストールします。

- libxerces-c-dev
- libxalan-c-dev
- python3-dev
- swig
- libboost-date-time-dev
- libxml2-utils

コマンド:
```
apt install libxerces-c-dev libxalan-c-dev python3-dev swig libboost-date-time-dev libxml2-utils
```

libboost-date-timeはSampleLoggerで使っています。
libxml2-utilsはrun.py中で呼び出しているxmlintコマンドが収納されています。

DAQ-Middlewareのソースコードの取得:
```
git clone https://github.com/h-sendai/DAQ-Middleware.git
```

DAQ-Middlewareというディレクトリができますのでそこに移動して
make, make installを実行します。

```console
$ cd DAQ-Middleware
$ make
$ sudo make install
```

これでDAQ-Middlewareがインストールできました。
