gccだとx86。ARMでやるにはiphone繋げてxcodeコンパイル。cocos2d-xでやる。

# 方法
```$ gcc -m32 -o hoge hoge.c```
- m32: 32bit指定(-m64もある)
- -o hoge: 出力ファイル名
- hoge.c: コンパイルファイル名

## gccについて
- Macに入っているのはXcodeについてくるやつ
```
$ gcc --version
Apple LLVM version 8.1.0 (clang-802.0.42)
Target: x86_64-apple-darwin16.5.0
Thread model: posix
InstalledDir: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
```

- 純粋なgccコンパイラではないため、予期せぬ動作をすることがある

### 純粋なgccコンパイラのインストール
- ```$ brew install gcc```
- gccのリンクを書き換えるにはMacの設定をいじる必要があるので、.bash_profileにaliasを追加
  - ```alias gcc6='/usr/local/Cellar/gcc/6.3.0_1/bin/gcc-6'```
- コンパイルするときは、```$ gcc6 -m32 -o hoge hoge.c```