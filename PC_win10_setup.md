## PC（Windows10）環境構築
    ※この資料は、Windows10を対象として記載しています。
### ・Raspberry Pi Imagerのインストール
 Raspberry Pi用のLinuxOSイメージファイルをmicroSDカードに書き込むためにインストールします。<br>
 別のソフトをお持ちの場合には、インストールは不要です。
        
1. 以下のURLにアクセスしてください。<br>
https://www.raspberrypi.com/software/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver1.7.1 が最新バージョンです。
1. ダウンロードした、インストーラーを実行してください。
1. Raspberry Pi Imagerの画面が起動すれば、インストールは終了です。
<img src="https://user-images.githubusercontent.com/5668197/159108282-af955812-4ee6-45d6-84db-be64e91874a8.png" width="500px">
<br><br>

### ・VNC Viewのインストール
Raspberry Piにリモートアクセスするために、VNC Viewerをインストールします。<br>
Raspberry Piに直接ディスプレイや、キーボードを接続して操作する場合には、インストールは不要です。
        
1. 以下のURLにアクセスしてください。<br>
https://www.realvnc.com/en/connect/download/viewer/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver6.22.207が最新バージョンです。
![1-2-1-VNC Viewのインストール_Moment]
<img src="https://user-images.githubusercontent.com/5668197/158602692-8904b6f8-3a27-4bb2-9214-ae124bbcd6ae.jpg" width="50%">

1. ダウンロードした、インストーラーを実行してください。
1. PC画面左下の「スタート」をクリックし「RealVNC」内の「VNCViewer」をクリックしてください。
1. VNC Viewerの画面が起動すれば、インストールは終了です。
<img src="https://user-images.githubusercontent.com/5668197/158602771-6583c1d1-6782-4004-9de1-d0354c0b6cd6.jpg" width="50%">
<br><br>

### ・SPIKEアプリのインストール<br>
SPIKEのファームウェアを最新にするために、SPIKEアプリをインストールします。

1. 以下のURLにアクセスしてください。<br>

  注意：RasPikeは最新のSPIKE アプリ（3.x.x)では動作しません。必ず下記のlegacyアプリサイトよりSPIKE App2を使用してください。

https://education.lego.com/en-us/downloads/spike-legacy-app/software

もしSPIKE App3に更新してしまった場合には
https://afrel.co.jp/product/spike/technology-spike/basic/software-basic/54122/
を参考にSPIKE App2へのダウングレードを行なってください。


1. Windows用のインストーラーをダウンロードしてください。<br>
SPIKEアプリには、MicroSoftStoreアプリと、ダウンロード版のアプリの2種類があります。<br>
アプリのバージョンを固定するために、ダウンロード版をお勧めします。<br>
「ダウンロードインストーラー」をクリックしてください。<br>
※この資料作成時では、ver2.0.4が最新バージョンです。
<img src="https://user-images.githubusercontent.com/5668197/158602839-0daeca2c-77f7-43b8-88b0-b418ed2c44e3.jpg" width="50%">

1. ダウンロードした、インストーラーを実行してください。
1. SPIKEアプリが起動すれば、インストールは終了です。
<img src="(https://user-images.githubusercontent.com/5668197/158602878-1c457633-b26d-428e-a974-54ae683c4de6.jpg" width="50%">
<br><br>

### ・Mu Editor
SPIKEに、RasPike用のPythonプログラムを書き込むために、Mu Editorをインストールします。ETロボコンではMu Editorを使った入れ方が正式なやり方になります。<br>

1. 以下のURLにアクセスしてください。<br>
https://codewith.mu/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver1.1.1が最新バージョンです。
<img src="https://user-images.githubusercontent.com/5668197/158608376-9d4c7aab-2d9b-480f-9e45-6404d1af7c14.jpg" width="50%">
<img src="https://user-images.githubusercontent.com/5668197/158608391-ede56d65-9724-4844-896a-371668f28f9d.jpg" width="50%">

3. ダウンロードした、インストーラーを実行してください。
3. Mu Editorが起動します。途中にモード選択画面が表示されます。"Lego MicroPython"を選択してください。<br>
<img src="https://user-images.githubusercontent.com/5668197/158608411-aff31870-9f10-4eea-ae20-4d5205e9cc27.jpg" width="50%">

エディタ画面が表示すれば、インストールは終了です。（最初の起動には少々時間がかかります。）

<img src="https://user-images.githubusercontent.com/5668197/158608434-1c2e9ce5-b721-43dc-a37e-2bc45e7513b9.jpg" width="50%">
<br><br>


### ・Visual Studio Code（オプショナル)
SPIKEに、RasPike用のPythonプログラムを書き込むためにインストールし、SPIKE用のプラグインをインストールします。<br>
Visual Studio Codeを用いたSPIKEへのインストールは主にSPIKE上でのプログラム開発、デバッグを想定しており、RasPike環境を使用している上では参加者が行う必要はありません。<br>

1. 以下のURLにアクセスしてください。<br>
https://code.visualstudio.com/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver1.65.2が最新バージョンです。
<img src="https://user-images.githubusercontent.com/5668197/158605309-827fdb03-49af-4ae3-864a-d29b0e522294.jpg" width="50%">

3. ダウンロードした、インストーラーを実行してください。
3. Visual Studio Codeが起動します。

<img src="https://user-images.githubusercontent.com/5668197/158605371-616c2ada-04d0-410a-82a4-a83def585881.jpg" width="50%">

5. SPIKE用のプラグインをインストールするために、Extensionアイコンをクリックします。
5. 検索バーに、”SPIKE”と入力して、”LEGO SPIKE Prime / MINDSTORMS Robot Inventor Extension”を選択します。
5. installボタンを押して、インストールしてください。

<img src="https://user-images.githubusercontent.com/5668197/158606022-42d03119-ab44-4070-b633-219f3ed53ca5.jpg" width="500px">

8. Extensions のInstalledに、”LEGO SPIKE Prime / MINDSTORMS Robot Inventor Extension”が表示されていれば、インストールは終了です。<br>

<img src="https://user-images.githubusercontent.com/5668197/158605463-78771b6c-f1be-4212-826e-26cf479e85c7.jpg" width="300px">
<br><br>

