## 文法、記法
- AT&Tアセンブリ文法とインテル記法がある
  - AT&Tアセンブリ文法はx86とか。インテル記法はARM。

## 32bitと64bit
- addやmovのあとにはsizeのsuffixをつける必要がある
  - addlやmovl
  - オペレーションサフィックス: https://ja.wikibooks.org/wiki/X86%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9/GAS%E3%81%A7%E3%81%AE%E6%96%87%E6%B3%95
  - コンパイル時に32bitか64bitか指定する場合はいらない -m32, -m64

## AT&Tアセンブリ文法でのアセンブリの書き方
- インテル記法と書き方が逆
  - add r0, r1 なら、r1 = r0 + r1
  - mov r0, r1 なら、r0→r1

## ロードやストア
- ldrやstrはmovを使う
  - アドレスオペランドを使ってmovでロードを行う
  - AT&Tアセンブリ文法: ディスプレイスメント(ベースレジスタ, オフセットレジスタ, スケーラ) = インテル記法: [ベースレジスタ + ディスプレイスメント + オフセットレジスタ * スケーラ]
  - https://ja.wikibooks.org/wiki/X86%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9/GAS%E3%81%A7%E3%81%AE%E6%96%87%E6%B3%95

## %0とか%1がわけわかんなくて辛い
- [hoge]”r”(hogehoge)と定義すると、%0とかではなく、%[hoge]で定義できる

## ラベル指定
- ラベルは処理の前に付ける。そうすることでjmpでラベルの位置に飛ぶことができる
```c
asm volatile (
    "loop: \t\n"
      "mov (%[array], %[i], 4), %[tmp] \t\n"  // array[i]の値をtmpに格納  arrayの先頭ptr+(i*4byte)の値 → tmp
      "add %[tmp], %[ret] \t\n"     // ret += tmp
      "add $0x01, %[i] \t\n"        // i++
      "cmp %[i], %[size] \t\n"      // i < size の結果をステータスレジスタに格納
      "ja loop \t\n"                     // i < size がtrueならloopラベルにジャンプ
    :[ret]"=&r"(ret), [tmp]"+&r"(tmp), [i]"+&r"(i)
    :[array]"r"(array), [size]"r"(size)
  );
```

## 条件分岐とループ
- 条件分岐はCMP
  - CMP命令は、指定したソース・オペランドを比較し、EFLAGSと呼ばれるステータスレジスタに結果を格納する
  - この結果とjmpの組み合わせでforを実現できる
    - https://codezine.jp/article/detail/485

# 困ったときのリファレンス
  - http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0205ij/Chdcffdb.html
  - http://www.sci10.org/on_gcc_asm.html