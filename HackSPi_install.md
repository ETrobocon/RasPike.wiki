# HackSPiの開発環境セットアップの手順を示します。

## １．開発環境の物理的構成
　HackSPiの構成は以下のようになっており、
　PC、RaspberryPi、SPIKEによって成り立っています。
　それぞれの開発環境の構築が必要です。
![RasPike構成](https://user-images.githubusercontent.com/5668197/158397962-09574f8a-19c1-41c0-b276-e1f98f1c406d.png)

　環境構築では、インターネット経由で設定する部分があります。プロキシ経由しない環境をご用意いただくか、
　ネットワーク管理者等に確認し、Raspberry Pi側に設定してください。

## 2．全体の流れ
　2-1.PC側に必要なソフトウェアをインストールします。（PC環境構築）
　2-2.RaspberryPi側の環境を構築します。（Raspberry Pi環境構築）
　2-3.SPIKE側の環境を構築します。（SPIKE環境構築）
　2-4.Raspberry Piと、SPIKEを接続させます。（Raspberry Piと、SPIKEの接続）
　2-5.動作確認します。（動作確認）

## 3．インストール手順
### ・PC（Windows10）環境構築
    ※この資料は、Windows10を対象として記載しています。
    ・Etcherのインストール
        Raspberry Pi用のLinuxOSイメージファイルをmicroSDカードに書き込むためにインストールします。
        別のソフトをお持ちの場合には、インストールは不要です。
        
        1.以下のURLにアクセスしてください。
            https://www.balena.io/etcher/
        2.Windows用のインストーラーをダウンロードしてください。
            ※この資料作成時では、ver1.7.7 が最新バージョンです。
        3.ダウンロードした、インストーラーを実行してください。
        4.Etcherの画面が起動すれば、インストールは終了です。
        
    ・VNC Viewのインストール
        Raspberry Piにリモートアクセスするために、VNC Viewerをインストールします。
        Raspberry Piに直接ディスプレイや、キーボードを接続して操作する場合には、インストールは不要です。
        
        1.以下のURLにアクセスしてください。
            https://www.realvnc.com/en/connect/download/viewer/
        2.Windows用のインストーラーをダウンロードしてください。
            ※この資料作成時では、ver6.22.207が最新バージョンです。
        3.ダウンロードした、インストーラーを実行してください。
        4.PC画面左下の「スタート」をクリックし「RealVNC」内の「VNCViewer」をクリックしてください。
        5.VNC Viewerの画面が起動すれば、インストールは終了です。
        
    ・SPIKEアプリのインストール
        SPIKEのファームウェアを最新にするために、SPIKEアプリをインストールします。
        
        1.以下のURLにアクセスしてください。
            https://education.lego.com/ja-jp/downloads/spike-app/software
        2.Windows用のインストーラーをダウンロードしてください。
            SPIKEアプリには、MicroSoftStoreアプリと、ダウンロード版のアプリの2種類があります。
            アプリのバージョンを固定するために、ダウンロード版をお勧めします。
            「ダウンロードインストーラー」をクリックしてください。
            ※この資料作成時では、ver2.0.4が最新バージョンです。
        3.ダウンロードした、インストーラーを実行してください。
        4.SPIKEアプリが起動すれば、インストールは終了です。
        
    ・Visual Studio Code
        SPIKEに、HackSPi用のPythonプログラムを書き込むためにインストールし、SPIKE用のプラグインをインストールします。
        この後に記載する、Mu Editorを利用する場合には、インストールは不要です。

        1.以下のURLにアクセスしてください。
            https://code.visualstudio.com/
        2.Windows用のインストーラーをダウンロードしてください。
            ※この資料作成時では、ver1.65.2が最新バージョンです。
        3.ダウンロードした、インストーラーを実行してください。
        4.Visual Studio Codeが起動します。
        5.SPIKE用のプラグインをインストールするために、Extensionアイコンをクリックします。
        6.検索バーに、”SPIKE”と入力して、”LEGO SPIKE Prime / MINDSTORMS Robot Inventor Extension”を選択します。
        7.installボタンを押して、インストールしてください。
        8.Extensions のInstalledに、”LEGO SPIKE Prime / MINDSTORMS Robot Inventor Extension”が表示されていれば、インストールは終了です。

    ・Mu Editor
        SIKEに、HackSPi用のPythonプログラムを書き込むために、Mu Editorをインストールします。
        上記に記載してある、Visual Studio Codeを利用する場合には、インストールは不要です。

        1.以下のURLにアクセスしてください。
            https://codewith.mu/
        2.Windows用のインストーラーをダウンロードしてください。
            ※この資料作成時では、ver1.1.1が最新バージョンです。
        3.ダウンロードした、インストーラーを実行してください。
        4.Mu Editorが起動すれば、インストールは終了です。（最初の起動には少々時間がかかります。）

