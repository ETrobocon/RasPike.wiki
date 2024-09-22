** 2024/8/1 SPIKEのasp.binを0.0.4に更新しています。**

**2024/6/30現在、本モードは開発中です。動作の保証はしていません。**

# RasPike-ARTモード

RasPike-ARTモードはSPIKE側にSPIKE-RTで作られた受信ソフトウェア[RasPike-ART](https://github.com/ytoi/RasPike-ART)を利用するモードです。
通常のRasPikeと比較して、以下の特徴があります（RasPike-ARTの特徴から一部抜粋）。

- SPIKE側のプログラムがmicro pythonではなく、SPIKE-RTを使用しており、リアルタイム性が高まっている
　RasPikeのデータ送信周期は30msecほどかかっていましたが、RasPike-ARTでは10msecとなっています（もう少し早くなる可能性あり)
- USB接続を用いているので、ポートがA-F全て利用可能
- RasPikeはETロボコン用として決まった構成（ポートと繋ぐもの）に限定されていましたが、任意のデバイスをつなげて利用することができます
- EV3RTのAPIではなく、SPIKE-RTのAPIを使うことができるため、SPIKEから得られる情報量が多いです
　ジャイロは３軸の情報が取れますし、Hubのディスプレイ、スピーカーなども利用できます

現在はRasPikeのRasPike-ARTブランチで公開していますが、そのうちこちらをデフォルトにしたいと考えています。


# 構成

RasPike-ARTモードでの構成は以下のようになります。RasPikeで従来使っていたDポートのシリアル線は不要になり、USBだけで通信が完結します。

**注意！）USBケーブルは充電専用のケーブルでは動作しません。通信ができるUSBケーブルを使う必要があります。**

![RasPike-ART structure](https://github.com/ETrobocon/RasPike/assets/790672/09cb78a3-5d7c-4723-8979-ddf6c4c2d7a1)

そのため、A-Fポートが全て使えます。

# 使い方

## RaspberryPiのOS

通常のRasPike同様にBullseye(32bit)を用います。下記を参照してください。
[OSの環境設定](https://github.com/ETrobocon/RasPike/wiki/Raspi_setup)

## ファイルの取得

RasberryPiの任意のディレクトリで必要なファイルを取得します。（masterに統合された場合はcheckoutが不要になる見込みです）

```
git clone https://github.com/ETrobocon/RasPike.git
cd RasPike
git checkout RasPike-ART
git submodule update --init --recursive
```

## SPIKEへのプログラム書き込み

### 書き込み環境のセットアップ
SPIKEヘの書き込みにはpythonを使うため、その環境をセットアップします。

```
cd sdk/workspace
make -f ../common/Makefile.raspike-art setup_spike_env
```

ちょっと時間がかかりますが、これでRasPike-ART/toolsにpythonの仮想環境が作成されます。同時にUSBで通信するのに必要な環境を持ってきます。

この作業は一度やればそのあとやる必要はありません。

### SPIKEへの書き込み

SPIKEの電源を落としてUSBを抜き、Bluetoothボタンを押したまま再度差し込みます。ボタンがカラフルに変化するまで押し続けます。これがDFUモードに入った状態です。
[https://afrel.co.jp/product/spike/technology-spike/basic/software-basic/54122/](https://afrel.co.jp/product/spike/technology-spike/basic/software-basic/54122/)　の「Connect your Hub in Update Mode」の説明も参考にしてください。

この状態で、
```
make -f ../common/Makefile.raspike-art update_spike
```

と打ち込みます。

```
Writing memory...
0x08008000  130600 [=========================] 100% 
Exiting DFU...
Finished
+ rm -rf firmware.dfu
```

のような表示が出たら書き込み終了です。
この作業はSPIKE側のプログラムが更新された場合に毎回行う必要があります。

## RaspberryPi側のプログラムのコンパイル

サンプルでsample_c5のspike版sample_c5_spikeがありますので、それをコンパイルしてみます。

その前に、RasPike-ARTモードに切り替えるための設定として、Makefile.incにある記述について説明します。

sample_c5_spike/Makefile.incを見ると

```
USE_RASPIKE_ART=1
```

という記述があります。この記述を行うことにより、sample_c5_spikeはRasPike-ARTのプログラムだということが認識されます。
起動時のでdevice_configもsdk/common/device_config.txtではなく、sdk/common/device_config_raspike-art.txtが使われるように変更されます。
必要なincludeパスも通りますので、

```
#include "spike/pup/motor.h"
#include "spike/pup/colorsensor.h"
```

のような記述でSPIKE-RTと同じAPIを使うことが可能です。

makeはRasPikeと同様に

```
make img=sample_c5_spike
```

とすることで、必要なライブラリ(RasPike-ART)が結合されます。

## プログラムの実行

SPIKEのセンターボタンを長押しして、一度電源を切ります。USBで接続しているときはSPIKEのディスプレイには3x3の四角が表示された状態になります。
そこで、再度センターボタンを押すと、「ET」の文字が現れて、SPIKE側の受けが準備できていることを知らせます。

その状態で、workspaceで

```
make start
```

とすることでプログラムが実行されます。


## プログラムの停止

ctrl+cでプログラムを停止します。その後SPIKEのセンターボタンを長押しして電源を切ります。

再度やる場合はSPIKEのON->RasPiのプログラム実行

の順でやります。この順がずれたり、他の機器をUSBで繋いでいる場合には接続がうまくいかないことがあります。
（この辺りの制限は[https://github.com/ytoi/RasPike-ART](https://github.com/ytoi/RasPike-ART)の「通信用のAPI」を参照ください）

# APIの対応

SPIKE-RTのAPIがほぼ使えます。
[https://spike-rt.github.io/spike-rt/en/html/index.html](https://spike-rt.github.io/spike-rt/en/html/index.html)

制限などは下記を参照して下さい。
[https://github.com/ytoi/RasPike-ART](https://github.com/ytoi/RasPike-ART)

EV3に関するAPI（モーターとかセンサー、ブロックに関するもの）は使えません。使用した場合は

```
[WARN] RasPike-ART does not support EV3 API(addr = 128)
```

のようなprint文が出ます（APIによってはこれが出ず、無効な値が帰る場合もあります)。
ASP3の関数は使用できます。

# RasPike-ARTの更新

RasPike-ARTが更新される場合があります。
その場合、以下のようにして更新をしてください。
(今sdk/workspaceにいるとします)

```
cd ../../
git submodule update --remote 
cd sdk/workspace
make clean_art
make clean
```

RasPike-ARTが更新された場合、spikeのバイナリも更新されていることがあるため、SPIKEのプログラムの更新を行なってください。

# SPIKEファームの戻し方
元の教育用ファームに戻したい場合、以下のページを参考にファームをダウンロードしてください。
RasPikeを使う場合にはSPIKEファームのver2系を入れてください。ver3では動作しません。

# その他

まだASP3に組み込んでの動作確認が不十分なので、確認して何かあればissueをあげてもらえると助かります。


