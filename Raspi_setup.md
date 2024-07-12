## Raspberry Pi 環境構築

### Raspberry Pi OSのインストール

Raspberry Pi OSのバージョンは、Debian version: 11 (Bullseye)32bit版を使います。\
(注意:最新版のDebian version: 12 (Bookworm)32bit ではありません。)\
[Raspberry Pi Imager](https://www.raspberrypi.com/software/) を使って、Raspberry Pi OSのイメージファイルを、microSDカードに書き込みます。  

1. [Raspberry Pi Imager](https://www.raspberrypi.com/software/) を起動してください。\
    ![RaspberryPIImagerの起動直後の画面](https://github.com/ETrobocon/RasPike/assets/27123966/6388c9b3-8512-4fe6-8a8f-a8d28c370577)
2. 「Raspberry Piデバイス」から、「Raspberry Pi 4」を選択してください。\
    ![デバイスの選択](https://github.com/ETrobocon/RasPike/assets/27123966/b218d22c-ce7d-4d27-ae2c-203d56231317)
3. 「OS」から、「Raspberry Pi OS(Legacy, 32bit) Debian Bullseye」を選択してください。\
     注意:最新版のDebian Bookworm ではありません。\
    ![OSイメージBullseyeを選択](https://github.com/ETrobocon/RasPike/assets/27123966/8ad87ce0-2856-4aa1-b59f-3ddb7b16b495)
4. 「ストレージ」をクリックして、書込み先のmicroSDカードを指定してから、[次へ]をクリックしてください。\
    ![ストレージの選択](https://github.com/ETrobocon/RasPike/assets/27123966/cf67af1d-f5eb-4d81-8f06-b276f39d2b42)
5. 「設定を編集する」を選択してください。\
    ![カスタマイズ](https://github.com/ETrobocon/RasPike/assets/27123966/0a42e0fc-4236-4bac-b232-e6481ee39da3)
6. 「ホスト名」をクリックしてホスト名を入力してください。\
    ホスト名は、Raspberry Piに接続する際に利用します。記録しておいてください。\
    ※この資料では、デフォルトの設定で、説明しています。
7. 「ユーザー名とパスワードを設定する」をクリックして、設定してください。\
    セキュリティを確保するために、必ずusernameと、passwordをデフォルト以外の値に変えてください。\
    Raspberry Piに接続する際に利用します。記録しておいてください。\
    ※この資料では、デフォルトの設定で、説明しています。\
    ![usernameとpassword](https://github.com/ETrobocon/RasPike/assets/27123966/4675d5f1-95cb-491e-9791-cfd5807ee349)
8. Wi-Fiの設定をするために「Wi-Fiを設定する」をクリックしてください。\
    通常PCが利用しているwifi設定が設定されています。\
    SSIDをステルスモードにしている環境では、「ステルスSSID」にチェックをつけてください。\
    WiFiを使う国は、お住まいの国を設定して下さい。\
    ![Wi-Fiの設定](https://github.com/ETrobocon/RasPike/assets/27123966/c52ec4fd-af82-412e-b398-64ccec260356)
9. 「ロケール設定をする」をクリックして、お住まいの地域を選択してください。\
    また、キーボードレイアウトは、使用中のキーボードに合わせて設定して下さい。\
    ![ロケール設定](https://github.com/ETrobocon/RasPike/assets/27123966/13282c92-3e11-4269-83e9-250d08b336b4)
10. SSHでの接続を有効にするために、[サービス]タブの「SSHを有効化する」にチェックを入れ、「パスワード認証を使う」を選択して下さい。\
    <img width="542" alt="Raspberry_Pi_Imager_1.8.5_ssh_enable" src="https://github.com/user-attachments/assets/40811efd-6fd2-4e82-9d20-8c5ac7f7ce5f">  

11. 「保存」をクリックして、設定を保存してください。\
    <img width="542" alt="Raspberry_Pi_Imager_1 8 5_save_settings" src="https://github.com/user-attachments/assets/a837298a-b972-4cb0-821a-a9bb31b7428c">
12. 「設定」が終わったら、「はい」をクリックして下さい。\
![OSイメージの書き込み開始](https://github.com/ETrobocon/RasPike/assets/27123966/9d2ce412-5f2c-4ced-afdd-7fa0109a2999)
13. 必要な設定が完了し、問題なければ、「はい」をクリックして、OSの書き込みを開始して下さい。\
![最終警告](https://github.com/ETrobocon/RasPike/assets/27123966/8dcc631d-fb00-43cd-9390-944e4117f442)
14. 以下のメッセージが表示されたらOSの書込みは終了です。PCから、microSDカードを取り出してください。
![書き込み完了](https://github.com/ETrobocon/RasPike/assets/27123966/c956e2c2-0ec3-4c7a-a206-9244de47707e)

### ・[PCとRaspberry Piの接続](Connect_pc_raspi)
