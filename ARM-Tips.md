## ARM
- ARMはx86とは書式が異なる

## ラベル
- ラベルは6文字以内で，先頭の文字は英大文字でなければならない。以降の文字は英大文字、数字のいずれでもよい。
- DC，DS，IN，OUT，EXIT及び機械語の命令につけられたラベルは、その領域又は命令語(マクロ命令のときは命令群)の先頭の語のアドレスを示す
- START命令につけられたラベルは、別のプログラムの入口名として参照できる

## LDR, STR命令
- LDR, STRには[ポストインデックス](http://mix.kumikomi.net/index.php/%E3%83%9D%E3%82%B9%E3%83%88%E3%82%A4%E3%83%B3%E3%83%87%E3%83%83%E3%82%AF%E3%82%B9%E3%83%BB%E3%82%A2%E3%83%89%E3%83%AC%E3%83%83%E3%82%B7%E3%83%B3%E3%82%B0)という使い方がある
  - ```LDR r0, [r1], #1``` とすると、r1のメモリからr0レジスタにロードを行った後、r1にオフセット(`#1`)が加算されてr1に書き戻される
  - http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0204ij/CIHGJHED.html

## ステータスレジスタ
- 命令コードの接尾に条件をつけると、その条件に満たない場合は実行されない
  - SUBEQとかをやろうと思ったが、できなかった
  - http://qiita.com/edo_m18/items/a7c747c5bed600dca977

## アドレス境界について
- http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0473bj/Cihdbfje.html

## シフト演算について
- http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0204ij/Cjacbgca.html

## 論理演算について
- http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0802aj/Cihdafai.html

## エンディアン変換とは
- [エンディアン変換とは？](http://decomo.info/wiki/programming/%E3%83%90%E3%82%A4%E3%83%88%E3%82%AA%E3%83%BC%E3%83%80%E3%83%BC%E3%81%AE%E5%A4%89%E6%8F%9B_%E3%83%90%E3%82%A4%E3%83%88%E3%82%B9%E3%83%AF%E3%83%83%E3%83%97)

## フレキシブル第2オペランドについて
- [フレキシブル第2オペランド](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0204ij/Cihbeage.html)
  - Operand2 と表記されている部分は定数を入れることもできるが、レジスタに格納されたビットパターンをシフトまたはロテートさせることもできる

## リファレンス
- 本家本元
  - http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0205ij/Chdcffdb.html
- ラベル
  - http://www.ics.teikyo-u.ac.jp/wcasl/spec.html
- ステータスレジスタ
  - http://qiita.com/edo_m18/items/a7c747c5bed600dca977