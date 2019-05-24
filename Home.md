Welcome to the DAQ-Middleware wiki!

ときどき寄せられる質問をまとめておくページです。

- [DAQコンポーネント間で2MB以上のデータを送ることができない](#over_2MB)

## <a name="over_2MB">Q. DAQコンポーネント間で2MB以上のデータを送ることができない

A. DAQ-Middlewareが利用しているomniORBではデータ転送の最大サイズの
デフォルトが2MBになっています。このため、デフォルトでは
DAQコンポーネント間で2MBのデータ(実際にはコンポーネントヘッダ、
フッタ、omniORBのヘッダ等ありますのでユーザーの実験データとしては
2,097,044バイト)を送ろうとするとエラーになります。

設定で2MB以上のデータを送ることが可能です。
方法はふたつあります。

1. omniORBの設定ファイルで設定する。

(CentOS7, Scientific Linux 7, Raspbianの場合は/etc/omniORB.cfg) に
以下の設定を追加します。下の例は4MB (4MB = 4*1024*1024 = 4194304)を設定する
例です。

    giopMaxMsgSize = 4194304

複数のPC間でデータ転送を行っている場合は両方のPCの設定ファイルに
書いてください。

2. run.pyの-Mオプションを使う

run.pyにはgiopMaxMsgSizeを指定する-Mオプションがあるので-Mで
大きさを指定してください。4MBを指定する場合は -M 4194304 と指定
するか -M 4m と指定してください(mはMegaの意味)。

参考: [ommiORBマニュアル:4.6  GIOP and interoperability options](http://omniorb.sourceforge.net/omni41/omniORB/omniORB004.html#toc24)
