## アイデア
- 実験
  - 全探索、ナイーブ解
    - 数え上げ (包除原理など) で困ったら全探索
  - 本線の戦略
  - 証明してからコーディング
  - 境界値、コーナーケース
  - 一部をローカルで実行するとよいことがある
  - `No` のみを出力するコードを提出してみる
  - 思いついたことを書く
  - 難易度からのメタ読み
- 検索、Wolfram、OEIS
- 式変形
- 固定する変数と変化させる変数
- 対称性により簡単になる
- 2つ・4つの領域に分割する
- 逆順に処理
- クエリを順番に処理するとは限らない (クエリ先読み)
- 二分探索
- 平方分割 (√n)
- 01 でマスクする
  - または -1, 1
- 添字を 1 ずらす
  - n 進数
  - 「k 日目」も 0-indexed で扱うのがよい
- データ数が限られていて、実はナイーブ解でも間に合う
- 最大値・最小値
  - DP
  - 二分探索
  - 貪欲法
- 2次元座標で考える
  - クエリを `x` で並べ替えて処理
- 累積和
  - 範囲の和 → 端点で増減 → 値の範囲が限定されている場合、いもす法
  - しゃくとり法は変数が多くなる。累積和やいもす法で代用できることがある
- 連結性と Union-Find
  - 「連結されているものを一つずつ分解する」には、代わりに逆方向で連結していくことを考える
- ビットフラグで状態を表す
  - とくに 24 以下のとき
  - アルファベットも
- 乱択、ハッシュ
- 何度も使う値はキャッシュする
  - とくに、累乗は O(n) ですべて求められる

最短経路問題
- 辺を静的に構築して MLE となるとき、動的に辺を生成する
- 解けないときは、01-BFS、偽頂点を考える
- 01-BFS
  - コスト 1 の行動が何を表すのかを考える
  - コスト 1 で行かれる頂点を考える (隣接しているとは限らない)
- 超頂点・偽頂点
  - 頂点や辺を追加する

貪欲法
- ソートで解決しない場合、優先度付きキューを試す

DP
- 配る、貰う、メモ化再帰
- 確定していない情報を状態として残す
- bit DP: 単純な全探索の上位互換？
- 空間計算量を大きく削減できることがある

コレクション
- 高次元配列には、LINQ を使うときのためにジャグ配列を使う (書きやすさ重視)
- [Array クラス](https://docs.microsoft.com/ja-jp/dotnet/api/system.array)のメソッド
- 配列を使わなくても、Dictionary や HashSet でよいことがある
- コレクション クラス
  - https://docs.microsoft.com/dotnet/api/system.collections.generic
  - https://docs.microsoft.com/dotnet/api/system.collections.specialized
- Stack
  - 複数のオブジェクトを集めると消えるとき
  - List で済むこともある

## 注意
考察は正しいのに実装が正しくないとき
- 数値の型・範囲 (long, double)
- `1L << i` (long)
- 添字 (1-indexed)
  - `dp[n + 1]`
- 変数を更新する順序
- 最大値・最小値の初期値
  - `int.MinValue, 0, int.MaxValue`
- データの中に重複がある
  - Distinct
- 考えすぎて余計な処理を追加することがある
- ループ中の変数の範囲
  - とくに二重 `for` ループの範囲が変則的なとき
- ループ中でのリストの削除
  - ループ変数を予めキャッシュ

処理時間
- 10^8 回程度なら意外と処理可能
- `IList<T>` 型のインデクサーへのアクセスはとても遅い。`T[]` や `List<T>` のままで使う
  - `T[]` が最も速い
- DFS の中では、IList 以外の foreach はしない
  - `T[]` や `List<T>` など、インデクサーは OK。`HashSet<T>` など、列挙すると遅い
- `new int[n].Select(_ => Read()).ToArray();` を使っても for 文を使っても、実行時間はそれほど変わらない (メモリ使用量は変わる)
- 他の言語バージョンで提出する

## 二分探索
- Array.BinarySearch メソッドや List.BinarySearch メソッドでは、重複する値を検索する場合、その最初のインデックスが返ってくるとは限りません。
- [二分探索のライブラリ化](https://sakapon.wordpress.com/2019/12/20/binary-search/)

## 再帰による全探索
- Action を渡す
- https://atcoder.jp/contests/past201912-open/tasks/past201912_g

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
