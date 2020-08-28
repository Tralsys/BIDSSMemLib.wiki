# BIDS Shared Memory Library

## For users
[BVE5 / BVE6での使用方法はこちら](./bve5)  
[openBVEでの使用方法はこちら](./obve)

## For developers
[BIDSSMemLibの開発にご協力していただける方へはこちら](./devenv)  
[BIDSSMemLibを用いてソフトウェアを開発していただける方へはこちら](./devwithbsml)

## Type of BSML
### Simulator Side Plugin
- [bve5](./bve5)  
  Plugin for BVE5 and BVE6
- [obve](./obve)  
  Plugin for openBVE

### Dev Support Libraries
- [rw](./rw)  
  Reader and Writer Library
- [structs](./structs)  
  defines the structs
- [SMemCtrler](./smemctrler)  
  BIDS向けに, SMemIFを操作する機能を実装したライブラリ
- [SMemIF](./smemif)  
  共有メモリを操作する機能を実装したライブラリ

### Executable File
- [DataChecker](./DataChecker)  
  BIDS Shared Memoryで共有されているデータを確認するツール
- [InputTester](./InputTester)  
  BVEに向けて操作指令を送出するソフトウェア

### Others
- [BIDSSMemLib](./Full-Pack)
