
# Day3 forループとrange文化

- `for` は「回数が決まっている繰り返し」に強い。
- C#の `for (int i = 0; i < n; i++) { ... }` と違い、Pythonは `in` と `:` とインデントで書く。
- `{}` がないので、インデントが構文の一部。
- `range()` は終了値を含まない文化（`range(5)` → 0,1,2,3,4）。
- `range(開始, 終了, ステップ)` で増分や逆順も可能。

```python
# 0〜4を出力
for i in range(5):
    print(i)

# 1〜5を出力
for i in range(1, 6):
    print(i)

# 2刻み
for i in range(0, 10, 2):
    print(i)

# 逆順
for i in range(5, 0, -1):
    print(i)
```

---

- リストやタプルなど「イテラブル」も直接回せる。

```python
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)
```

- インデックスも欲しい場合は `enumerate()` を使う。

```python
for idx, fruit in enumerate(fruits, start=1):
    print(idx, fruit)
```

---

## 事故ポイント

- `range()` の終了値を含まない → 初学者は「5が出ない」事故多発。
- インデント忘れ → `IndentationError`。
- `enumerate()` の `start` は表示番号だけ変わる。リストの添字は0始まりのまま。
- C系の `for` と書き方が違いすぎて最初は戸惑う。

---

## 感情温度

- 😵（終了値含まないのか…）  
- 😏（でもインデントでスッキリ見えるのは気持ちいい）  
- 🤓（`enumerate()`便利！）

---

## 再利用可能性

- `range()` のパターンはコピペで流用可。
- `enumerate()` はログ出力やデバッグで活躍。
- リスト直渡しループはC#の `foreach` 的に使える。

---

[[Python公式: for文の説明](https://docs.python.org/ja/3/tutorial/controlflow.html#for-statements)](https://docs.python.org/ja/3/tutorial/controlflow.html#for-statements)


