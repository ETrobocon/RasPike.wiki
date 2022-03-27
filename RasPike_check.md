## 動作確認
### RasPikeの開発環境準備
1. Raspberry Piとモバイルバッテリーを給電用ケーブルで接続してください。
1. Raspberry Piに、VNCViewerで接続してください（慣れている方はSSHで接続しても良いです）
1. Terminalを開いて、workフォルダーに移動してください。<br>
`cd work`<br>
1. 次のコマンドを実行して、RasPike開発環境を取得します。<br>
`git clone https://github.com/ETrobocon/RasPike.git`<br>
<br><br>

### ・サンプルプログラムの動作確認
1. RasPike/sdk/workspace フォルダに移動してください。<br>
`cd RasPike/sdk/workspace`<br>
1. make img=(アプリ名）というコマンドを実行して、サンプルプログラムをコンパイルします。<br>
`make img=sample_c5`<br>
※ここでは、例として、”sample_c5”というアプリをコンパイルしています。
1. コンパイルが成功すると、"asp"という実行ファイルが作成されます。
<br><br>


### ・プログラムの実行
1. SPIKEの電源を入れると、LEDにアニメーションで時計の表示がされます。正しくポートにモーター、センサー類がセットされていない場合、この表示が出続けます。数秒経って切り替わらない場合は、（[Raspberry PiとSPIKEの接続](Connect_raspi_spike)）でポートの接続を確認してください。
1. SPIKEの電源が入っていて、LEDマトリクスに、”ET”と表示されていることを確認してください。<br>
Visual Studio Codeを使ったプログラムの実行の場合、”ET”は表示されず、通常のSPIKEのLED表示(ハートマーク)がされます。この場合には、本体ボタンを操作して2番のスロットのプログラムを実行してください。
1. Raspberry Pi側で、先ほど作成された"asp"ファイルが存在するフォルダーで次のコマンドを入力して、プログラムを実行します。<br>
ロボットが動きますので注意してください。<br>
`make start`<br>

1. ロボットの動きを止めるときは、先にRaspberry Pi側で、「Crtl＋C」を押してプログラムを終了させてください。その後、SPIKEの正面の丸ボタンを3秒ほど長押ししてください。<br>
<br>

### ・通信が切れた時の表示
RasPike側が通信開始を検出した後、RasPi側からの通信が一定時間(5秒)途絶えた時、SPIKE側の電源を切って再起動することを示すための表示が出ます。この状態ではRasPi側のプログラムを動かしても反応しませんので、一度SPIKEの電源を切って、ET表示が出てから再度RasPiのプログラムを動かしてください。

<img src="https://user-images.githubusercontent.com/790672/160270483-1950840c-98d1-42a8-8860-60d6441295db.jpg" width="400px"/>




<br>
【注意】SPIKEの電源を入れたまま何度もSPIKEのプログラムを実行しているとSPIKE側のpythonがどんどん重くなり、性能が悪くなります。<br>
走行させるたびにSPIKEの電源を切るようにしてください。<br>
<br><br>


### ・gdbを使った実行(オプショナル)

Linux上で動作しているため、aspファイルに対しいてgdbでのデバッグができます。

```
gdb asp
gdb) set environment LD_PRELOAD=../../../raspi_simple_setjmp/libssetjmp.so
gdb) handle SIGUSR2 noprint nostop pass
gdb) run -d ../common/device_config.txt
```
で実行できます。シミュレータではSIGUSR2をプライオリティ変更のとりがとして利用しているので、SIGUSR2をgdbがトラップせずにaspアプリ側に渡す必要があります。
libssetjmp.soの置いている場所に合わせて変更してください。

.gdbinitに書いておく方法もあります。
.gdbinit
```
set environment LD_PRELOAD=../../../raspi_simple_setjmp/libssetjmp.so
handle SIGALRM nostop noprint pass
handle SIGUSR2 nostop noprint pass
run -d ../common/device_config.txt
```

ただし、これを行う場合には~/.gdbinitの方にも以下の記述が必要です。
```
add-auto-load-safe-path /home/pi/work/RasPike/sdk/workspace/.gdbinit
```

workspaceがある実際の場所に変更してください。



ただし、以下のことに注意ください。
EV3RTで動作しているタスクは、RasPike上では１つのスレッド内でタスクを切り替えて動作しています。そのため、gdbでみるとスレッドはThread1がメインタスクでこの中でEV3RTのマルチタスク処理が動いています。Thread2はSPIKEからのイベント待ちのスレッドです。また、breakなどをかけすぎると、タイムアウトで正常に動作しなくなることがあります。不正アクセスなどの調査程度の利用にしてください。
