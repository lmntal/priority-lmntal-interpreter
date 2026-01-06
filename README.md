# Priority LMNtal Interpreter

ルールに優先度を付加した LMNtal モデルの状態空間構築を行うインタプリタです。
LMNtal のメタインタプリタをベースにしています。
`priority_interpreter.use` によりモジュールを呼び出すことで使用できます。
使用例は `examples` ディレクトリを参照してください。

## 事前準備

- SLIM (LMNtal 実行処理系)

## 使い方

1. SLIM のオプション `-I` で `priority_interpreter` モジュールが定義されたファイルのあるディレクトリを指定します．
2. LMNtal プログラム内で `priority_interpreter.use` によりモジュールを呼び出します．

## 例

- `a2c.lmn`

```
priority_interpreter.use.

ret = priority_interpreter.run(
  {init={a, a, a.}},
  {rules=[
    {a :- b.},
    {b :- c.}
  ]}
).
```

上記の LMNtal モデルは，3つの `a` を初期状態として持ちます．
`rules` のリストは優先度の高い順にルールの集合を持ち，今回は `a :- b.` のルールが `b :- c.` のルールよりも優先度が高くなっています．
このモデルの状態空間では，`a` がすべて `b` に変化した後に，`b` が `c` に変化します．

状態空間の可視化には [lmnToDot](https://github.com/lmntal/lmnToDot) を使用できます．