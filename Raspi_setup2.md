## Raspberry Pi 環境構築

### Raspberry Pi OSのインストール

Raspberry Pi OSのバージョンは、Debian version: 11 (Bullseye)32bit版を使います。\
(注意:最新版のDebian version: 12 (Bookworm)32bit ではありません。)\
[Raspberry Pi Imager](https://www.raspberrypi.com/software/) を使って、Raspberry Pi OSのイメージファイルを、microSDカードに書き込みます。  

1. [Raspberry Pi Imager](https://www.raspberrypi.com/software/) を起動してください。\
    ![RaspberryPIImagerの起動直後の画面](./images/Raspberry_Pi_Imager_1.8.5_boot.png)
2. 「Raspberry Piデバイス」から、「Raspberry Pi 4」を選択してください。\
    ![デバイスの選択](./images/Raspberry_Pi_Imager_1.8.5_device.png)
3. 「OS」から、「Raspberry Pi OS(Legacy, 32bit) Debian Bullseye」を選択してください。\
     注意:最新版のDebian Bookworm ではありません。\
    ![OSイメージBullseyeを選択](./images/Raspberry_Pi_Imager_1.8.5_os_image_Bullseye.png)
4. 「ストレージ」をクリックして、書込み先のmicroSDカードを指定してから、[次へ]をクリックしてください。\
    ![ストレージの選択](./images/Raspberry_Pi_Imager_1.8.5_Storage.png)
5. 「設定を編集する」を選択してください。\
    ![カスタマイズ](./images/Raspberry_Pi_Imager_1.8.5_Customization.png)
6. 「ホスト名」をクリックしてホスト名を入力してください。\
    ホスト名は、Raspberry Piに接続する際に利用します。記録しておいてください。\
    ※この資料では、デフォルトの設定で、説明しています。
7. 「ユーザー名とパスワードを設定する」をクリックして、設定してください。\
    セキュリティを確保するために、必ずusernameと、passwordをデフォルト以外の値に変えてください。\
    Raspberry Piに接続する際に利用します。記録しておいてください。\
    ※この資料では、デフォルトの設定で、説明しています。
    ![usernameとpassword](./images/Raspberry_Pi_Imager_1.8.5_username_password.png)
8. Wi-Fiの設定をするために「Wi-Fiを設定する」をクリックしてください。\
    通常PCが利用しているwifi設定が設定されています。\
    SSIDをステルスモードにしている環境では、「ステルスSSID」にチェックをつけてください。\
    WiFiを使う国は、お住まいの国を設定して下さい。\
    ![Wi-Fiの設定](./images/Raspberry_Pi_Imager_1.8.5_wifi.png)
9. 「ロケール設定をする」をクリックして、お住まいの地域を選択してください。\
    また、キーボードレイアウトは、使用中のキーボードに合わせて設定して下さい。\
    ![ロケール設定](./images/Raspberry_Pi_Imager_1.8.5_Set_locale.png)
10. 「保存」をクリックして、設定を保存してください。\
11. 「設定」が終わったら、「はい」をクリックして下さい。
![OSイメージの書き込み開始](./images/Raspberry_Pi_Imager_1.8.5_Write_the_OS_image.png)

12. 必要な設定が完了し、問題なければ、「はい」をクリックして、OSの書き込みを開始して下さい。\
![最終警告](./images/Raspberry_Pi_Imager_1.8.5_Final_Warning.png)

13. 以下のメッセージが表示されたらOSの書込みは終了です。PCから、microSDカードを取り出してください。
![書き込み完了](./images/Raspberry_Pi_Imager_1.8.5_Finish.png)
