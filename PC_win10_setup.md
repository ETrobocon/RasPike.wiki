## PC（Windows10）環境構築
    ※この資料は、Windows10を対象として記載しています。
### ・Etcherのインストール
 Raspberry Pi用のLinuxOSイメージファイルをmicroSDカードに書き込むためにインストールします。<br>
 別のソフトをお持ちの場合には、インストールは不要です。
        
1. 以下のURLにアクセスしてください。<br>
https://www.balena.io/etcher/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver1.7.7 が最新バージョンです。
1. ダウンロードした、インストーラーを実行してください。
1. Etcherの画面が起動すれば、インストールは終了です。
<br><br>

### ・VNC Viewのインストール
Raspberry Piにリモートアクセスするために、VNC Viewerをインストールします。<br>
Raspberry Piに直接ディスプレイや、キーボードを接続して操作する場合には、インストールは不要です。
        
1. 以下のURLにアクセスしてください。<br>
https://www.realvnc.com/en/connect/download/viewer/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver6.22.207が最新バージョンです。
1. ダウンロードした、インストーラーを実行してください。
1. PC画面左下の「スタート」をクリックし「RealVNC」内の「VNCViewer」をクリックしてください。
1. VNC Viewerの画面が起動すれば、インストールは終了です。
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
1. ダウンロードした、インストーラーを実行してください。
1. SPIKEアプリが起動すれば、インストールは終了です。
<br><br>

### ・Visual Studio Code
SPIKEに、HackSPi用のPythonプログラムを書き込むためにインストールし、SPIKE用のプラグインをインストールします。<br>
この後に記載する、Mu Editorを利用する場合には、インストールは不要です。

1. 以下のURLにアクセスしてください。<br>
https://code.visualstudio.com/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver1.65.2が最新バージョンです。
1. ダウンロードした、インストーラーを実行してください。
1. Visual Studio Codeが起動します。
1. SPIKE用のプラグインをインストールするために、Extensionアイコンをクリックします。
1. 検索バーに、”SPIKE”と入力して、”LEGO SPIKE Prime / MINDSTORMS Robot Inventor Extension”を選択します。
1. installボタンを押して、インストールしてください。
1. Extensions のInstalledに、”LEGO SPIKE Prime / MINDSTORMS Robot Inventor Extension”が表示されていれば、インストールは終了です。
<br><br>

### ・Mu Editor
SIKEに、HackSPi用のPythonプログラムを書き込むために、Mu Editorをインストールします。<br>
上記に記載してある、Visual Studio Codeを利用する場合には、インストールは不要です。

1. 以下のURLにアクセスしてください。<br>
https://codewith.mu/
1. Windows用のインストーラーをダウンロードしてください。<br>
※この資料作成時では、ver1.1.1が最新バージョンです。
1. ダウンロードした、インストーラーを実行してください。
1. Mu Editorが起動すれば、インストールは終了です。（最初の起動には少々時間がかかります。）
<br><br>
