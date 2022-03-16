## Raspberry Piと、SPIKEの接続

### ・専用ケーブルによる接続
Raspberry Pi のGPIOと、SPIKEのDポートを専用のケーブルで接続します。<br>
接続するポートは以下を参照してください。
![Raspi接続図](https://user-images.githubusercontent.com/5668197/158588181-da9b67fb-8fe9-4acc-beb6-613b77bc5e09.png)

### ・Raspberry Piと、SPIKEのUSB接続
Raspberry Pi のUSB Type-Aポートと、SPIKEのmicor USB Type-Bポートを、SPIKE付属のケーブルで接続します。<br>

### ・SPIKEと、センサー、モーターの接続
さらに、SPIKEの各ポートに以下のように各種センサーやモータを接続します。<br>
```
アームモータ : A
右モータ : B
左モータ : E
カラーセンサー : C
超音波センサー : F
serial通信 : D
```
これで、Raspberry Piと、SPIKEの接続は終了です。
<br><br>


＝＝＝途中＝＝＝