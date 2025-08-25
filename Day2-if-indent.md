# Day2: if文とインデント文化

## 🧪 摩擦ログ
- `{}` がない。インデントが構文の一部。
- `if 条件:` の後は必ずコロン（:）＋改行＋インデント。
- インデント幅はスペース4つが推奨（PEP8）。
- 変数名に `input` を使うと組み込み関数が上書きされる。
- C#の `if (x > 5) { ... }` と書き方が大きく異なる。
- インデントを忘れると `IndentationError` が出る。

## 😅 感情温度
- 「インデントが構文の一部」という文化差に最初は戸惑い。
- でも波括弧がないぶん、コードがスッキリ見えるのは気持ちいい。

## ♻ 再利用の芽
- 条件分岐テンプレとしてDay3以降のループ判定に流用可能。
- 入力判定コードは大文字小文字無視やログ保存に拡張できる。

## 💻 コード例
```python
# ユーザーに数字を入力してもらい、5より大きいか判定
num_str = input("数字を入力してください: ")
num = int(num_str)

if num > 5:
    print("5より大きいです")
else:
    print("5以下です")
```

## 🔗 関連リンク
- [[Day2のGitHubリポジトリを見る](https://github.com/typoassetts20-blip/day2-if-indent)]
  (https://github.com/typoassetts20-blip/day2-if-indent)
- [[Python公式: if文とインデントの説明](https://docs.python.org/ja/3.13/faq/design.html#why-does-python-use-indentation-for-grouping-of-statements)]
  (https://docs.python.org/ja/3.13/faq/design.html#why-does-python-use-indentation-for-grouping-of-statements)

---

