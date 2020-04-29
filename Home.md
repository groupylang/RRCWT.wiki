Welcome to the RRCWT wiki!

# RCWT
[RCWT](https://hackmd.io/@skyrabbit/Sk0ZiwzmI)はskyrabbitとdolceが作成した仮想マシンである。上のリンクと最新の情報ではいくつか異なる点があるので注意してほしい。
## メモリ
- テキスト: 命令列
- データ: 静的データ領域
- レジスタ
- スタック: 関数呼び出しに関するデータ領域
- ヒープ: 動的データ領域
- スタックポインタ: スタックの先頭
- ベースポインタ: 引数とローカル変数の先頭
## スレッド
- メイン
- JIT
- デバッグ
## 命令セット
```
NOP   0x00  BP    0x02  STORE 0x04  LOAD  0x05
PUSH  0x06  POP   0x07  ADDR  0x10  SUBR  0x11
MULR  0x12  DIVR  0x13  GT    0x14  GE    0x15
EQ    0x16  AND   0x18  OR    0x19  NOT   0x1a
SHL   0x1c  SHR   0x1d  ADDI  0x20  SUBI  0x21
MULI  0x22  DIVI  0x23  GOTO  0x40  EXIT  0x41
CALL  0x42  RET   0x43  IFGT  0x44  IFGE  0x45
IFEQ  0x46  NEW   0x50  SET   0x51  GET   0x52
IOUT  0xfe  SOUT  0xff
```
## Links
https://magazine.rubyist.net/articles/0006/0006-YarvManiacs.html