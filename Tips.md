## アイデア
- 二分探索
- 01 でマスクする
- 逆順に処理
- [Array クラス](https://docs.microsoft.com/ja-jp/dotnet/api/system.array)のメソッド
- ビットフラグで状態を表す
  - とくに 24 以下のとき
  - アルファベットも

## 注意
- 数値の型・範囲 (long, double)
- 添え字 (1-indexed)
  - `dp[n + 1]`
- 変数を更新する順序
- 最大値・最小値の初期値
  - `int.MinValue, 0, int.MaxValue`
- ループ中でのリストの削除
  - ループ変数を予めキャッシュ
- DFS の中では、IList 以外の foreach はしない

## 二分探索
- Array.BinarySearch メソッドや List.BinarySearch メソッドでは、重複する値を検索する場合、その最初のインデックスが返ってくるとは限りません。
- [二分探索のライブラリ化](https://sakapon.wordpress.com/2019/12/20/binary-search/)

## 再帰による全探索
- Action を渡す
- https://atcoder.jp/contests/past201912-open/tasks/past201912_g

## 出力
Console.WriteLine の呼び出し回数が多い場合は遅くなる。

(1) string.Join

```cs
// 最初
var r = new List<int>();

// 最後
Console.WriteLine(string.Join("\n", r));
```

(2) AutoFlush = false

```cs
// 最初
Console.SetOut(new System.IO.StreamWriter(Console.OpenStandardOutput()) { AutoFlush = false });

// 最後
Console.Out.Flush();
```

## 開発環境の注意
- C# 6
- タブ
- 名前空間
- クラス名
- プロジェクトのプロパティ

## 参照
- [C# 演算子 (C# リファレンス)](https://docs.microsoft.com/ja-jp/dotnet/csharp/language-reference/operators/)
- [標準の数値書式指定文字列](https://docs.microsoft.com/ja-jp/dotnet/standard/base-types/standard-numeric-format-strings)
- [.NET の正規表現](https://docs.microsoft.com/ja-jp/dotnet/standard/base-types/regular-expressions)
- [Avant-Garde Code](https://avant-garde-code.hatenablog.com/)
