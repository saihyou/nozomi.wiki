# nozomi
Stockfish( https://github.com/official-stockfish/Stockfish )ベースの将棋プログラムです。  
一部、Apery( https://github.com/HiraokaTakuya/apery )を参考にしています。

# コンパイル
Visual Studio 2017とgcc 4.8を主に使用してコンパイルしています。  

# 動作環境
64bitOSでのみ動作します。  
また、pext命令を使用しており、BMI2命令が使用可能なCPUでのみ動作します。

# nozomi実行ファイル
## 20160529
第26回世界コンピュータ将棋選手権出場時の評価関数バイナリと適当に作った定跡ファイルを同梱しています。  

## 20161015
第4回電王トーナメント出場時の評価関数バイナリ（決勝トーナメント時）を同梱しています。定跡ファイルは20160529と同じです。

## 20170514
第27回世界コンピュータ将棋選手権で決勝リーグに行けたら使用するはずだった評価関数バイナリを同梱しています。
定跡は、まふ定跡SM版Ver.11を同梱しています。
https://github.com/mafu-opening-theory/Shogi_opening_theory

今回からコンパイルをVisual Studio 2017に変更しました。