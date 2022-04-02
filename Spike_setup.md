## SPIKEの環境構築
### ・PCとSPIKEの接続
PCとSPIKEを、SPIKE付属のUSBケーブルで接続してください。<br>
自動的にSPIKEの電源が入ります。<br>
※電源が入らない場合は、SPIKEの正面の丸ボタンを押してください。
<br><br>

### ・SPIKEのOS更新
1. SPIKEアプリを起動してください。
![3-1-1-ファームウェアの更新_Moment](https://user-images.githubusercontent.com/5668197/158626703-f2df598d-b22c-4e4e-a108-17120cc8fc60.jpg)
SPIKEのOSが最新でない場合には、OSの更新画面が表示されます。<br>
更新ボタンを押してOSを更新してください。<br>
![3-1-2-ファームウェアの更新_Moment(2)](https://user-images.githubusercontent.com/5668197/158626727-3d9f62b1-8dcb-4ab9-a8f6-25ed4d5bf895.jpg)
1. SPIKEアプリを終了させてください。
1. OSを更新した後は、SPIKEを再起動してください。<br>
※SPIKEの正面の丸ボタンを長押しすることで電源を切ることができます。
<br><br>

### ・SPIKE用プログラムの取得（PC上で行います)
SPIKE側で動かすRasPikeプログラムを取得します。これはPC上での作業になります。<br>
以下のコマンドでソースコードを、取得してください。<br>

git clone https://github.com/ETrobocon/RasPike.git

Zipファイルでダウンロードする場合は、次のようになります。ただし、RasPike環境は今後更新が予想されるので、上記のようにgitからcloneしてくる方が良いでしょう。<br>
1. 「<>Code」の「Code」を選択し、「Download Zip」を選択してください。
![3-1-3-SPIKE側プログラムの取得](https://user-images.githubusercontent.com/5668197/159103651-10821351-3705-450c-83f2-7022d403383f.png)
1. ダウンロードしたZipファイルを任意のフォルダーで解凍してください。<br>
解凍したフォルダー内の、「spike」というフォルダー内に存在するpythonプログラムが、SPIKE側で動かすプログラムです。
<br><br>　

### ・PCからSPIKE用プログラムの転送
PCからSPIKEにRaspike用プログラムを転送する方法には、Mu Editorか、Visual Studio Codeを使うパターンがあります。<br>
Visual Studio Codeを使う方法は主にSPIKE側のデバッグ用途です。標準プログラム上で動作するため、パフォーマンスが悪くなります。競技で使用するにはMu Editorでメインプログラムを書き換える方法を使用してください。<br>

#### Mu Editorの場合（推奨のやり方)

#### 注意！

この手順ではSPIKEの起動プログラムとしてraspike_etrobo.pyを起動するようにファイルを書き換えます。
この作業を行うと、RasPikeのプログラムを書き込んだ状態だと**SPIKE教育用プログラムや次に紹介するVisual Studio Codeでの接続ができなくなります**。その場合、「raspike_etrobo.py」をSPIKEに書き込むのと同じ手順で、spikeディレクトリにある「**main.py**」をSPIKE側に書き込んでください。


1. PCとSPIKEを、SPIKE付属のUSBケーブルで接続してください。
1. Mu Editorを起動してください。<br>
![3-2-1-raspike_etroboの書き込み_Moment(2)](https://user-images.githubusercontent.com/5668197/158629230-c5f9a1bc-73a9-45d7-bf68-bdaf58235d2c.jpg)
1. raspike_etrobo.py を読み込んでください。
1. 「ファイル」メニューをクリックしてください。
![3-2-2-raspike_etroboの書き込み_Moment(3)](https://user-images.githubusercontent.com/5668197/158629286-327d658f-c6f5-4889-aa5c-23a08ddd8397.jpg)
1. 画面右下の「コンピュータのファイル：」の中の"raspike_etrobo.py"を右クリックして、「main.pyをデバイスに書き込む」を選んでください。
![3-2-3-raspike_etroboの書き込み_Moment(4)](https://user-images.githubusercontent.com/5668197/158629307-551a39c0-b0bb-41e0-93bf-6b89f3ee84af.jpg)
1. 転送が終わると画面左下のステータスバーに、「デバイスへのコピーが成功しました。」と表示されます。<br>
※※転送には、少々時間がかかります。ステータスバーに表示されるまでしばらく待ってください。<br>
![3-2-4-raspike_etroboの書き込み_Moment(5)](https://user-images.githubusercontent.com/5668197/158629333-950cea37-1ca3-47a9-8565-9f9875131ba3.jpg)
<br><br>



#### Visual Studio Codeの場合(デバッグ用途のため、競技などでは使用しないでください)
1. PCとSPIKEを、SPIKE付属のUSBケーブルで接続してください。
1. Visual Studio Codeを起動してください。<br>
1. 画面左下のアイコンをクリックしてください。画面上部でSPIKEと接続するCOMポートを選んで、SPIKEと接続してください。<br>
※接続するCOMポートは、ご自身の環境によって異なります。<br>
![3-3-1- raspike_etroboの書き込み‗VSCode_Moment](https://user-images.githubusercontent.com/5668197/159101545-5a818c61-7abc-4b60-8354-9023dda517e6.jpg)
![3-3-2-raspike_etroboの書き込み‗VSCode_Moment](https://user-images.githubusercontent.com/5668197/159101564-e7bcc193-2b42-4198-a149-5321fd48e120.jpg)
1. raspike_etrobo.py を読み込んでください。
1. 画面右上の「LEGO Hub:Start Program」をクリックしてください。
![3-3-3-raspike_etroboの書き込み‗VSCode_Moment](https://user-images.githubusercontent.com/5668197/159101569-b50dd129-83b4-4285-a47d-d7e2d4454744.jpg)
1. 画面中央に現れる、スロット番号の2番を選んでプログラムを書き込んでください。
![3-3-4-raspike_etroboの書き込み‗VSCode_Moment](https://user-images.githubusercontent.com/5668197/159101599-71a44bd1-88b8-4167-9b9b-f5b6993b00d5.jpg)
1. 転送が終わるとVisual Studio Code には、次のような画面が表示されます。<br>
![3-3-5-raspike_etroboの書き込み‗VSCode_Moment](https://user-images.githubusercontent.com/5668197/159101605-8c60b284-6da2-4644-9890-238f76bf9dc1.jpg)
また、SPIKEが再起動し、SPIKEのLEDに「ET」と表示されてプログラム実行状態になります。
<br><br>

