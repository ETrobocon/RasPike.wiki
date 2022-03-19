## Raspberry Pi 環境構築

### ・Raspberry Pi OSのインストール
Raspberry Pi OSのバージョンは、Debian version: 11 (bullseye) 32bit版を使います。<br>
Raspberry Pi Imagerを使って、Raspbianのイメージファイルを、microSDカードに書き込みます。<br>

1. Raspberry Pi Imagerを起動してください。<br>
![1-1-RaspberryPIImagerのインストール](https://user-images.githubusercontent.com/5668197/159108814-4fa0c4bb-fd44-49c2-a9c1-03f3c5219cb0.png)
1. 「Operating System」から、「Raspberry Pi OS(32bit) Debian Bullseye」を選択してください。<br>
![2-1-1-RaspberryPiOSセットアップ‗RasPiImage](https://user-images.githubusercontent.com/5668197/159108783-b98400a8-eaae-4627-8ca7-4d325013b395.jpg)
1. 設定ボタン（ギアのマーク）を選択してください。<br>
![2-1-2-RaspberryPiOSセットアップ‗RasPiImage](https://user-images.githubusercontent.com/5668197/159108780-b963e683-560c-4dc6-97d1-cac653632e50.png)
1. 「Set hostname」をクリックしてホスト名を入力してください。<br>
※この資料では、デフォルトの設定で、説明しています。<br>
1. ssh接続を有効にするために、「Enable SSH」をクリックしてください。
1. 「set username and password」をクリックして、設定してください。<br>
※この資料では、デフォルトの設定で、説明しています。<br>
![2-1-3-RaspberryPiOSセットアップ‗RasPiImage](https://user-images.githubusercontent.com/5668197/159109200-a1ab4a67-d25e-4a0b-97ca-9c03f1779bdd.jpg)
1. wifiの設定をするために「Configure wifi」をクリックしてください。<br>
通常PCが利用しているwifi設定が設定されています。<br>
SSIDをステルスモードにしている環境では、「Hidden SSID」にチェックをつけてください。<br>
![2-1-4-RaspberryPiOSセットアップ‗RasPiImage](https://user-images.githubusercontent.com/5668197/159109809-172f5365-7bcb-4171-b097-cb61a4c0afd8.jpg)
1. 「Set locale settings」をクリックして、地域を選択してください。<br>
![2-1-5-RaspberryPiOSセットアップ‗RasPiImage](https://user-images.githubusercontent.com/5668197/159109209-e23c2eb9-0d75-48be-be71-d9240e67d182.jpg)<br>
1. 「SAVE」をクリックして、設定を保存してください。
1. 「Storage」から、Raspberr Pi OSを書き込むドライブを選択してください。
1. 書き込みが終了したら、PCから、microSDカードを取り出してください。
<br><br>

### ・PCとRaspberry Piの接続
Raspberry PiとPCをssh接続してRaspberry Piの設定を行います。

1. Raspberry Pi に作成したmicroSDカードを差し込んでください。
1. Raspberry Piとモバイルバッテリーを給電用ケーブルで接続してください。<br>
※wifiの設定をしていない場合や、wifiでの接続が失敗する場合には、PCとRaspberry PiをLANケーブルで接続してください。
1. PCのコマンドプロンプトを開いてください。
1. 次のコマンドを入力して、PCからRaspberry Piにssh接続します。<br>
`ssh pi@raspberrypi.local`<br>
1. 次のような画面が出た場合には、「C:\Users\ユーザー名¥.ssh\known_hosts」に書き込まれているssh情報が現在のものと一致していないため、該当行を削除するか、ファイル自体を削除する必要があります。特に問題がなければ、削除してください。
![2-2-4-ssh接続と基本設定_Moment(4)](https://user-images.githubusercontent.com/5668197/158618503-5bff2239-4c1f-4e6e-a37a-9fec6a04e316.png)
1. 次のような画面が出た場合には、”Yes”を入力して、Enterキーを押してください。
![2-2-2-ssh接続と基本設定_Moment(2)](https://user-images.githubusercontent.com/5668197/158615702-686a111b-cae3-4950-bc2f-884ded7cd88c.jpg)
1. パスワードを要求されるので、”raspberry”と入力してください。

1. 開発に必要なruby をインストールします。<br>
まずは、apt-get をアップデートします。<br>
`sudo apt-get upate`<br>
次に、rubyをインストールします。<br>
`sudo apt install ruby`<br>
インストール後に、”ruby -v” を入力すると、バージョンが表示されます。<br>
※この資料作成時では、ver2.7.4p191（2021-07-07 rebision a21a3b7d23が最新バージョンです。<br>

1. 開発に必要なshellをインストールします。<br>
`sudo gem install shell`
<br><br>

1. setjmp/longjmp特殊版をmakeします。<br>
次のコマンドを実行してmangleを行わないsetjmp/longjmpをmakeしてください。<br>
`mkdir work`<br>
`cd work`<br>
`git clone https://github.com/ytoi/raspi_simple_setjmp.git`<br>
`cd raspi_simple_setjmp`<br>
`make`<br>
<br><br>

### ・Raspberry Pi Cameraの設定と、リモート接続設定
Raspberry Cameraの設定と、PCとRaspberry Piのリモート接続設定を行います。

1. Raspberry Piにssh接続してください。
1. 次のコマンドを入力して、raspi-config ツールをインストールしてください。<br>
`sudo apt-get install raspi-config`<br>
1. raspi-config ツールを起動してください。<br>
`sudo raspi-config`<br>
1. 表示された設定画面で、次のように設定してください。<br>
![2-2-4-ssh接続と基本設定_Moment](https://user-images.githubusercontent.com/5668197/158619843-a5a096a4-3e6c-4fd3-ab3c-29c35f2814c2.jpg)
[3.Interface Options]→[I1.Legacy Camera]→＜Yes＞→＜Ok＞<br>
[3.Interface Options]→[I3.VNC]→＜Yes＞→＜Ok＞<br>
[1.System Options]→[S5.Boot]→[B3.Desktop] <br>
[2.Display Options]→[D5.VNC Resolution]→VNC接続時に利用したい解像度を選択→＜Ok＞<br>
    ※2022年3月18日現在、VNC接続時の解像度変更について、設定した解像度にならないという問題があるようです。<br>
1. 最後に、＜Finish＞→＜Yes＞を選びます。
<br><br>

### ・VNC接続のための設定
VNCViewerでの接続のために、HDMIの設定を変えます。

1. コマンドプロンプロから、ssh接続して、次のコマンドを入力してください。<br>
`sudo nano /boot/config.txt`<br>
1. 上記 config.txt ファイルの、21行目あたりに記載してある、”＃hdmi_force_hotplug=1”の先頭の＃を削除してください。<br>
保存方法は、”Crtl＋X”を押すと、セーブするかを聞かれるので、”Yes”を選択し、保存するファイル名を確認して、上書き保存してください。
![2-4-1-configの変更](https://user-images.githubusercontent.com/5668197/159106383-8eaf7a6a-7ee0-402e-a1a7-3ed8ef232506.jpg)
1. ここではリブートせずに、次の、SPIKEとのシリアル通信のための設定をしてから、リブートします。
<br><br>

### ・SPIKEとのシリアル通信のための設定
SPIKEとのシリアル通信のために、GPIOの接続を有効にします。

1. コマンドプロンプロから、ssh接続して、次のコマンドを入力してください。<br>
`sudo nano /boot/config.txt`<br>
1. 上記 config.txt ファイルの、最後の行に、”dtoverlay=uart5”と入力してください。<br>
保存方法は、”Crtl＋X”を押すと、セーブするかを聞かれるので、”Yes”を選択し、保存するファイル名を確認して、上書き保存してください。
![2-4-2-configの変更_Moment (2)](https://user-images.githubusercontent.com/5668197/158621425-4e446422-7450-4a99-89a8-aec2b8a906e5.jpg)
1. Raspberry Piをリブートします。次のコマンドを入力してください。<br>
`sudo reboot`<br>
1. 再度ssh接続して、次のコマンドを入力してください。<br>
`ls /dev/ttyA*`<br>
”/dev/ttyAMA1” が存在すれば設定は完了です。
<br><br>

### ・IPアドレスでの接続
1. IPアドレスでssh接続するために、以下のコマンドを入力してIPアドレスを確認します。<br>
`ifconfig`<br>
1. 表示された、wlan0に記載されている、IPアドレスを記録してください。
![2-5-1-ssh接続と基本設定_Moment(3)](https://user-images.githubusercontent.com/5668197/158622083-28658e3f-4dee-41d3-9c43-c8b82070c95a.jpg)
1. "exit”を入力し、ssh接続を切断します。<br>
`exit`<br>
1. LANケーブルを抜いて、ssh接続を無線で行います。<br>
次のコマンドを入力して、PCからRaspberry Piにssh接続します。<br>
`ssh pi@IPアドレス`<br>
1. 以下のような表示になれば、無線でのssh接続が成功しています。<br>
![2-5-2-ssh接続と基本設定_Moment(4)](https://user-images.githubusercontent.com/5668197/159099084-9e81f379-23d5-49ca-a661-487faf92da01.png)
<br><br>


### ・VNC Viewerでの接続
1. PC画面左下の「スタート」をクリックし「RealVNC」内の「VNC Viewer」をクリックしてください。
1. 起動したVNC Viewerに、Raspberry PiのIPアドレスを入力して接続します。
![2-6-1-VNC接続3_Moment](https://user-images.githubusercontent.com/5668197/158624089-c252fc60-6def-4883-a74f-5a9ceab7f77a.jpg)
1. Username と password の入力を求められます。<br>
”Pi” と ”raspberry" をそれぞれ入力してください。<br>
![2-6-2-VNC接続3_Moment(2)](https://user-images.githubusercontent.com/5668197/158624109-ba82a9c6-5275-4007-a677-0f819478ec0d.jpg)
1. VNC Viewerで接続すると、最初にSet Country 画面が表示されます。Countryの設定をしてください。<br>
![2-6-3-VNC接続3_Moment(3)](https://user-images.githubusercontent.com/5668197/158624138-e3a58678-8dee-4c1e-8b93-6e9d6367c5f6.jpg)
1. パスワードの変更を要求されます。パスワードの変更をしてください。
1. Screenの設定やWiFiの設定画面が表示されます。適宜設定してください。
1. ソフトウェアのアップデート画面が表示されます。ソフトウェアのアップデートは、30分程度かかります。時間に余裕があるときに実施してください。
1. セットアップが完了したら、Raspberry Piをリスタートさせます。<br>
![2-6-4-VNC接続3_Moment(5)](https://user-images.githubusercontent.com/5668197/158624178-f8ef1bfe-a697-40cb-b03e-8ac4df17a365.jpg)<br>
VNC Viewerが固まったように見えますが、画面右上の×マークで終了します。<br>
![2-6-5-VNC接続3_Moment(6)](https://user-images.githubusercontent.com/5668197/158624206-17c74b39-e3b4-43f4-be5f-7d25c8a8b548.jpg)
<br><br>
