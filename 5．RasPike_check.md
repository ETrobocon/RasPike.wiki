## 動作確認
### ・ev3rt simの開発環境準備
1. Raspberry Piとモバイルバッテリーを給電用ケーブルで接続してください。
1. Raspberry Piに、VNCViewerで接続してください（慣れている方はSSHで接続しても良いです）
1. Terminalを開いて、workフォルダーに移動してください。<br>
`cd work`<br>
1. 次のコマンドを実行して、ev3rt sim開発環境を取得します。<br>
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
1. SPIKEの電源を入れると、LEDにアニメーションで時計の表示がされます。正しくポートにモーター、センサー類がセットされていない場合、この表示が出続けます。数秒経って切り替わらない場合は、（[Raspberry PiとSPIKEの接続](4．connect_raspi_spike)）でポートの接続を確認してください。
1. SPIKEの電源が入っていて、LEDマトリクスに、”ET”と表示されていることを確認してください。<br>
Visual Studio Codeを使ったプログラムの実行の場合、”ET”は表示されず、通常のSPIKEのLED表示(ハートマーク)がされます。この場合には、本体ボタンを操作して2番のスロットのプログラムを実行してください。
1. Raspberry Pi側で、先ほど作成された"asp"ファイルが存在するフォルダーで次のコマンドを入力して、プログラムを実行します。<br>
ロボットが動きますので注意してください。<br>
`make start`<br>

1. ロボットの動きを止めるときは、先にRaspberry Pi側で、「Crtl＋C」を押してプログラムを終了させてください。その後、SPIKEの正面の丸ボタンを3秒ほど長押ししてください。<br>
<br>

<br>
【注意】SPIKEの電源を入れたまま何度もSPIKEのプログラムを実行しているとSPIKE側のpythonがどんどん重くなり、性能が悪くなります。<br>
走行させるたびにSPIKEの電源を切るようにしてください。<br>
<br><br>



