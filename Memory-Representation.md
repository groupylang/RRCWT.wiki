## 命令
32 bitを上位から順に8 bitずつopcode, operand0, operand1, operand2として扱う
```cpp
/* C++  */ struct { uint8_t, int8_t, int8_t, int8_t };
```
```Rust
/* Rust */ (u8, i8, i8, i8)
```
上のように**byteごとに分割して宣言することでエンディアンの違いを吸収できる**(はずである)。
## 整数
特記事項はない
clang++と同様の扱いである
## 真偽値
- true: 1
- false: 0
## 浮動小数点数
IEEE 754に基づいたメモリ表現である
`s eeeeeeee fffffffffffffffffffffff`
- s: sign
- e: exponent
- f: fraction
## 文字列
0を表すバイトで終わる連続する文字で表す
- 静的: data
- 動的: heap
## 関数(要検証)
引数、ローカル変数はスタックに格納される
- n番目の引数: ベースポインタ-n
- n番目のローカル変数: ベースポインタ+n

**TODO 戻り値**
## Box(ポインタ/参照)
ヒープ領域の先頭からのオフセットを整数と同様に表す
## オブジェクト
連続するヒープ領域を用いて表す
- フィールド: ABIに基づいたデータ表現で表す
- メソッド: コンパイラが静的ディスパッチする