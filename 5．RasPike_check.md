## 動作確認
### ・ev3rt simの開発環境準備
1. Raspberry Piとモバイルバッテリーを給電用ケーブルで接続してください。
1. Raspberry Piに、VNCViewerで接続してください。
1. Terminalを開いて、workフォルダーに移動してください。<br>
`cd work`<br>
1. 次のコマンドを実行して、ev3rt sim開発環境を取得します。<br>
`git clone https://github.com/ytoi/ev3rt_aspsim_raspi_linux.git ev3rtsim`<br>
<br><br>

### ・サンプルプログラムの動作確認
1. ev3rtsim/sdk/workspace フォルダに移動してください。<br>
`cd ev3rtsim/sdk/workspace`<br>
1. make img=(アプリ名）というコマンドを実行して、サンプルプログラムをコンパイルします。<br>
`make img=sensor_test`<br>
※ここでは、例として、”sensor_test”というアプリをコンパイルしています。
1. コンパイルが成功すると、"asp"という実行ファイルが作成されます。
<br><br>


### ・プログラムの実行
1. SPIKEの電源が入っていて、LEDマトリクスに、”ET”と表示されていることを確認してください。<br>
”ET”と表示されていない場合には、電源を入れて、2番のスロットのプログラムを実行してください。
1. Raspberry Pi側で、先ほど作成された"asp"ファイルが存在するフォルダーで次のコマンドを入力して、プログラムを実行します。<br>
ロボットが動きますので注意してください。<br>
`make start`<br>

1. ロボットの動きを止めるときは、SPIKEの正面の丸ボタンを長押ししてください。<br>
Raspberry Pi側は、「Crtl＋C」を押してプログラムを終了させてください。<br>

<br>
【注意】SPIKEの電源を入れたまま何度もSPIKEのプログラムを実行しているとSPIKE側のpythonがどんどん重くなり、性能が悪くなります。<br>
走行させるたびにSPIKEの電源を切るようにしてください。<br>
<br><br>



