## Raspberry Pi 環境構築

### ・Raspberry Pi OSのインストール
Raspberry Pi OSのバージョンは、Debian version: 11 (bullseye) 32bit版を使います。

1. 以下のURLにアクセスしてください。<br>
https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-32-bit
1. Raspberry Pi OS with desktop をダウンロードしてください。
1. ダウンロードしたZipファイルをすべて展開してください。<br>
Raspbianのイメージファイルが解凍されることを確認してください。<br>
この資料作成時では、"2022-01-28-raspios-bullseye-armhf.img" です。
1. Etcherを使って、Raspbianのイメージファイルを、microSDカードに書き込みます。
1. イメージファイルを書き込むと、"boot"という名前のSDカードが作成されます。<br>
bootフォルダー内に、”wpa_supplicant.conf”というファイルと”ssh”というファイルを作成してください。<br>
wpa_supplicant.conf はこちらから<br>
ssh はこちらから<br>
wpa_supplicant.confを任意のエディタで開き、ssid と pskの"####"の部分をご自身の環境に合わせて書き換えてください。<br>
1. PCから、microSDカードを取り出してください。
<br><br>

### ・PCとRaspberry Piの接続
Raspberry PiとPCをssh接続してRaspberry Piの設定を行います。

1. Raspberry Pi とPCを、LANケーブルで接続してください。
1. Raspberry Piとモバイルバッテリーを給電用ケーブルで接続してください。
1. PCのコマンドプロンプトを開いてください。
1. 次のコマンドを入力して、PCからRaspberry Piにssh接続します。<br>
”ssh pi@raspberrypi.local”
1. 次のような画面が出た場合には、「C:\Users\ユーザー名¥.ssh\known_hosts」に書き込まれているssh情報が現在のものと一致していないため、該当行を削除するか、ファイル自体を削除する必要があります。特に問題がなければ、削除してください。
1. 次のような画面が出た場合には、”Yes”を入力して、Enterキーを押してください。
1. パスワードを要求されるので、”raspberry”と入力してください。

1. 開発に必要なruby をインストールします。<br>
まずは、apt-get をアップデートします。<br>
"sudo apt-get upate"<br>
次に、rubyをインストールします。<br>
”sudo apt install ruby”<br>
インストール後に、”ruby -v” を入力すると、バージョンが表示されます。<br>
※この資料作成時では、ver2.7.4p191（2021-07-07 rebision a21a3b7d23が最新バージョンです。<br>

1. 開発に必要なshellをインストールします。<br>
”sudo gem install shell”
<br><br>


＝＝＝途中＝＝＝

