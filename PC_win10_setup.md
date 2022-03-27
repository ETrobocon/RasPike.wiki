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
![1-1-RaspberryPIImagerのインストール](https://user-images.githubusercontent.com/5668197/159108282-af955812-4ee6-45d6-84db-be64e91874a8.png)
<br><br>

### ・VNC Viewのインストール
Raspberry Piにリモートアクセスするために、VNC Viewerをインストールします。<br>
Raspberry Piに直接ディスプレイや、キーボードを接続して操作する場合には、インストールは不要です。
        
1. 以下のURLにアクセスしてください。<br>
https://www.realvnc.com/en/connect/download/viewer/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver6.22.207が最新バージョンです。
![1-2-1-VNC Viewのインストール_Moment](https://user-images.githubusercontent.com/5668197/158602692-8904b6f8-3a27-4bb2-9214-ae124bbcd6ae.jpg)
1. ダウンロードした、インストーラーを実行してください。
1. PC画面左下の「スタート」をクリックし「RealVNC」内の「VNCViewer」をクリックしてください。
1. VNC Viewerの画面が起動すれば、インストールは終了です。
![1-2-2-VNC Viewのインストール_Moment(2)](https://user-images.githubusercontent.com/5668197/158602771-6583c1d1-6782-4004-9de1-d0354c0b6cd6.jpg)
<br><br>

### ・SPIKEアプリのインストール<br>
SPIKEのファームウェアを最新にするために、SPIKEアプリをインストールします。

1. 以下のURLにアクセスしてください。<br>
https://education.lego.com/ja-jp/downloads/spike-app/software
1. Windows用のインストーラーをダウンロードしてください。<br>
SPIKEアプリには、MicroSoftStoreアプリと、ダウンロード版のアプリの2種類があります。<br>
アプリのバージョンを固定するために、ダウンロード版をお勧めします。<br>
「ダウンロードインストーラー」をクリックしてください。<br>
※この資料作成時では、ver2.0.4が最新バージョンです。
![1-3-1-SPIKEアプリのインストール1_Moment](https://user-images.githubusercontent.com/5668197/158602839-0daeca2c-77f7-43b8-88b0-b418ed2c44e3.jpg)
1. ダウンロードした、インストーラーを実行してください。
1. SPIKEアプリが起動すれば、インストールは終了です。
![1-3-2-SPIKEアプリのインストール1_Moment(2)](https://user-images.githubusercontent.com/5668197/158602878-1c457633-b26d-428e-a974-54ae683c4de6.jpg)
<br><br>

### ・Mu Editor
SPIKEに、RasPike用のPythonプログラムを書き込むために、Mu Editorをインストールします。<br>
この後に記載する、Visual Studio Codeを利用する場合には、インストールは不要です。

1. 以下のURLにアクセスしてください。<br>
https://codewith.mu/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver1.1.1が最新バージョンです。
![1-5-1-MU Editorのインストール_Moment](https://user-images.githubusercontent.com/5668197/158608376-9d4c7aab-2d9b-480f-9e45-6404d1af7c14.jpg)
![1-5-2-MU Editorのインストール_Moment(2)](https://user-images.githubusercontent.com/5668197/158608391-ede56d65-9724-4844-896a-371668f28f9d.jpg)
1. ダウンロードした、インストーラーを実行してください。
1. Mu Editorが起動します。途中にモード選択画面が表示されます。"Lego MicroPython"を選択してください。<br>
![1-5-3-MU Editorのインストール_Moment(3)](https://user-images.githubusercontent.com/5668197/158608411-aff31870-9f10-4eea-ae20-4d5205e9cc27.jpg)
エディタ画面が表示すれば、インストールは終了です。（最初の起動には少々時間がかかります。）
![1-5-4-MU Editorのインストール_Moment(4)](https://user-images.githubusercontent.com/5668197/158608434-1c2e9ce5-b721-43dc-a37e-2bc45e7513b9.jpg)
<br><br>


### ・Visual Studio Code
SPIKEに、RasPike用のPythonプログラムを書き込むためにインストールし、SPIKE用のプラグインをインストールします。<br>
上記の、Mu Editorを利用する場合には、インストールは不要です。

1. 以下のURLにアクセスしてください。<br>
https://code.visualstudio.com/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver1.65.2が最新バージョンです。
![1-4-1-1-VSCodeのインストール1_Moment](https://user-images.githubusercontent.com/5668197/158605309-827fdb03-49af-4ae3-864a-d29b0e522294.jpg)
1. ダウンロードした、インストーラーを実行してください。
1. Visual Studio Codeが起動します。
![1-4-1-2-VSCodeのインストール1_Moment(2)](https://user-images.githubusercontent.com/5668197/158605371-616c2ada-04d0-410a-82a4-a83def585881.jpg)
1. SPIKE用のプラグインをインストールするために、Extensionアイコンをクリックします。
1. 検索バーに、”SPIKE”と入力して、”LEGO SPIKE Prime / MINDSTORMS Robot Inventor Extension”を選択します。
1. installボタンを押して、インストールしてください。
![1-4-2-1VSCodeプラグイン1_Moment](https://user-images.githubusercontent.com/5668197/158606022-42d03119-ab44-4070-b633-219f3ed53ca5.jpg)
1. Extensions のInstalledに、”LEGO SPIKE Prime / MINDSTORMS Robot Inventor Extension”が表示されていれば、インストールは終了です。<br>
![1-4-3-1-VSCodeプラグイン2_Moment](https://user-images.githubusercontent.com/5668197/158605463-78771b6c-f1be-4212-826e-26cf479e85c7.jpg)
<br><br>

