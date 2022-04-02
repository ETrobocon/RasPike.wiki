## Raspberry PiとSPIKEの接続

### ・専用ケーブルによる接続
Raspberry Pi のGPIOと、SPIKEのDポートを専用のケーブルで接続します。<br>
接続するポートは以下を参照してください。
![raspigpio](https://user-images.githubusercontent.com/5668197/161368261-77c2a78d-38dc-4c17-80d7-737c17bceac6.png)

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
