# VMの命令セット

- exit
- cp
- add_ab
- mult_ab
- add_sp
- compare
- jump
- jump_eq
- call
- ret
- push
- pop
- set_vram
- get_vram
- _cmt
- _debug




# アセンブリ

VM命令とほぼ1対1対応




# VG言語

## 変数

- 宣言
  − var文
  - 関数定義の直下でのみ使える（たとえば while文の中では使えない）
- 代入
  - set文

```js
func main() {
  var x;      // 宣言
  set x = 42; // 代入
  return x;   // 参照
}
```

## 演算子

- `+`, `*`, `==`, `!=`
- 優先順位なし（`(` `)` で明示する）

## 関数

- 定義・呼び出し
- return

## 条件分岐

- case文
  - fall through なし
  - 条件式に truthy な式を指定すれば else 節相当になる

## 反復

- while文

## 値の型

- 値の型は符号あり整数のみ
- B言語に近い？（要調査）
