Welcome to the isp4520-sample wiki!

# LoRa版の通信仕様

### バイナリFRAME(１１バイト)

`ID-SN-XX-XX-B1-SN-YY-YY-YY-B2-CS`

- ID: 送信ノードID（DIP-SW）
- SN:センサシリアルナンバー
- XX-XX: 角度系測定値
- B1: 角度系バッテリー残量
- YY-YY-YY: 流量計測定値
- B2: 流量計バッテリー残量
- CS: チェックサム（フレームの合計下位8bitが0x00になるように付与）

### UARTからの出力フォーマット

「バイナリFRAMEをHEX文字列化(ハイフン繋ぎ),電波強度,SN比LF」

例： `00-00-00-00-00-00-00-00-00-00-00,-100,-8`
