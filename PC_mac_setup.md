## PC（Mac）環境構築
    ※この資料は、Macを対象として記載しています。12.2 Monterey M1 Macを使って記載していますが、他のバージョンでも動作はすると思います。

### ・Raspberry Pi Imagerのインストール
 Raspberry Pi用のLinuxOSイメージファイルをmicroSDカードに書き込むためにインストールします。<br>
 別のソフトをお持ちの場合には、インストールは不要です。
        
1. 以下のURLにアクセスしてください。<br>
https://www.raspberrypi.com/software/
1. Mac用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver1.7.1 が最新バージョンです。
1. ダウンロードした、dmgファイルを開きます。
開いたWindowでRaspberry Pi ImagerをAppicationにドラッグしてコピーしてください。
<img src="https://user-images.githubusercontent.com/790672/160262443-99e440e0-fa25-46f2-b562-a6f349b2b652.png" width="500px"/>

4. Finderを開き、「移動」->「アプリケーション」を開いて、中に「Rasberry Pi Imager」があればインストール完了です

<br><br>

### ・VNC Viewのインストール
Raspberry Piにリモートアクセスするために、VNC Viewerをインストールします。<br>
Raspberry Piに直接ディスプレイや、キーボードを接続して操作する場合には、インストールは不要です。
        
1. 以下のURLにアクセスしてください。<br>
https://www.realvnc.com/en/connect/download/viewer/
1. Mac用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver6.21が最新バージョンです。Intel用のバイナリですが、M1 Macでも動作します。
<img src="https://user-images.githubusercontent.com/790672/160262697-60aaf397-3844-4fdf-b181-fdd83ba40f16.png" width="50%"/>
<br>
3. ダウンロードされたファイルを開き、VNC ViewerをApplicationフォルダにコピーすれば終了です。
<br>
<img src="https://user-images.githubusercontent.com/790672/160262777-6bde7493-8cd2-4a9a-9743-144c5f508ed9.png" width="500px"/>

<br><br>

### ・SPIKEアプリのインストール<br>
SPIKEのファームウェアを最新にするために、SPIKEアプリをインストールします。

1. 以下のURLにアクセスしてください。<br>

  注意：RasPikeは最新のSPIKE アプリ（3.x.x)では動作しません。必ず下記のlegacyアプリサイトよりSPIKE App2を使用してください。

https://education.lego.com/en-us/downloads/spike-legacy-app/software

もしSPIKE App3に更新してしまった場合には
https://afrel.co.jp/product/spike/technology-spike/basic/software-basic/54122/
を参考にSPIKE App2へのダウングレードを行なってください。


1. Mac用のインストーラーをダウンロードしてください。<br>
SPIKEアプリには、MicroSoftStoreアプリと、ダウンロード版のアプリの2種類があります。<br>
アプリのバージョンを固定するために、ダウンロード版をお勧めします。<br>
「ダウンロードインストーラー」をクリックしてください。<br>
※この資料作成時では、ver2.0.5が最新バージョンです。
<img src="https://user-images.githubusercontent.com/790672/160262998-39f6e378-56fe-4f0f-8d27-61d1ad295d65.png" width="50%"/>

1. ダウンロードしたファイルを開いて、SPIKEプログラムをApplicationsフォルダに入れます
<img src="https://user-images.githubusercontent.com/790672/160263053-30636ee7-8209-4675-9eee-3751d0353017.png" width="500px" />

1. Finderを開き、「アプリケーション」-> 「SPIKE」を選択してダブルクリックします
- 起動中に```"SPIKEはインターネットからダウンロードされたアプリケーションです。開いてもよろしいですか？"```と出ますので、「開く」を選択して下さい。
- インターネットへのアクセスについても聞かれる場合があります。「許可する」を選択してください。

1. アプリが起動すれば、インストールは終了です。
<img src="https://user-images.githubusercontent.com/790672/160263310-160ba314-84c8-463d-a9f9-c355dd221f61.png" width="50%" />
<br><br>

### ・Mu Editor
SPIKEに、RasPike用のPythonプログラムを書き込むために、Mu Editorをインストールします。Mu Editorを使った方法がETロボコンとしての標準方法です。<br>

1. 以下のURLにアクセスしてください。<br>
https://codewith.mu/
1. Mac用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver1.1.1が最新バージョンです。
<img src="https://user-images.githubusercontent.com/790672/160263529-fa01d9ff-5806-4f31-a854-d12bcf3bb00a.png" width="50%" />
<br />
<img src="https://user-images.githubusercontent.com/790672/160263600-55afa6f8-2346-47ad-8173-7b61712e8028.png" width="50%" />
<br />

1. ダウンロードしたファイルをダブルクリックします。確認画面が出ますので、「Agree」を押してください
1. 以下の画面が出ますので、Mu EditorをApplicationsのアイコンにドラッグしてコピーしてください

<img src="https://user-images.githubusercontent.com/790672/160263661-3e36c55c-45ee-47fd-8c66-251387997f03.png" width="500px" />
<br />

3. Finderから「移動」->「アプリケーション」->「Mu Editor」を開いてください
3. Mu Editorが起動します。途中にモード選択画面が表示されます。"Lego MicroPython"を選択してください。
<img src="https://user-images.githubusercontent.com/790672/160263721-ca052ed5-8eb7-4b00-9bf2-e022bfd67799.png" width="500px" />
<br />

エディタ画面が表示すれば、インストールは終了です。（最初の起動には少々時間がかかります。）
<img width="50%"  src="https://user-images.githubusercontent.com/790672/160264089-9b92ac0e-b531-434a-ac48-73cc95d6a8fe.png">

<br><br>


### ・Visual Studio Code（オプショナル）
SPIKEに、RasPike用のPythonプログラムを書き込むためにインストールし、SPIKE用のプラグインをインストールします。<br>
Visual Studio Codeを用いたSPIKEへのインストールは主にSPIKE上でのプログラム開発、デバッグを想定しており、RasPike環境を使用している上では参加者が行う必要はありません。


1. 以下のURLにアクセスしてください。<br>
https://code.visualstudio.com/
1. Mac用のアプリケーションをダウンロードしてください。<br>
※この資料作成時では、ver1.65.2が最新バージョンです。
<img width="50%" alt="Visual Studio Codeダウンロード" src="https://user-images.githubusercontent.com/790672/160264204-01698a3c-a58e-44a4-8148-8d2ce1f603b4.png">
<br />

3. ダウンロードしたファイルをアプリケーションフォルダに移動して下さい
3. アプリケーションフォルダからVisual Studio Codeを開いてください（初回時のみ確認が出ますが、「開く」を選択してください)
3. Visual Studio Codeが起動します。(画面はWindows用ですが、Macでもほぼ同じです。)
<img src="https://user-images.githubusercontent.com/5668197/158605371-616c2ada-04d0-410a-82a4-a83def585881.jpg" width="50%" />

6. SPIKE用のプラグインをインストールするために、Extensionアイコンをクリックします。
6. 検索バーに、”SPIKE”と入力して、”LEGO SPIKE Prime / MINDSTORMS Robot Inventor Extension”を選択します。
6. installボタンを押して、インストールしてください。
<img src="https://user-images.githubusercontent.com/5668197/158606022-42d03119-ab44-4070-b633-219f3ed53ca5.jpg" width="50%" />

9. Extensions のInstalledに、”LEGO SPIKE Prime / MINDSTORMS Robot Inventor Extension”が表示されていれば、インストールは終了です。<br>
<img src="https://user-images.githubusercontent.com/5668197/158605463-78771b6c-f1be-4212-826e-26cf479e85c7.jpg" width="300px" />
<br><br>
