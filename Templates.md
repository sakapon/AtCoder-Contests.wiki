- [平面の幅優先探索](https://github.com/sakapon/AtCoder-Contests/blob/contests-2020/CSharp/Contests/ATC002/A2.cs)
- [bit DP](https://github.com/sakapon/AtCoder-Contests/blob/master/CSharp/PAST/PAST201912/I.cs)

## 入力 (2 変数)

```cs
	static int[] Read() => Array.ConvertAll(Console.ReadLine().Split(), int.Parse);
	static void Main()
	{
		var h = Read();
		int n = h[0], m = h[1];
		var ps = Array.ConvertAll(new int[n], _ => Read());
	}
```

マスの場合:
```cs
	static int[] Read() => Array.ConvertAll(Console.ReadLine().Split(), int.Parse);
	static void Main()
	{
		var z = Read();
		int h = z[0], w = z[1];
		var c = Array.ConvertAll(new int[h], _ => Read());
		var s = Array.ConvertAll(new int[h], _ => Console.ReadLine());
	}
```

## クエリ

```cs
	static int[] Read() => Array.ConvertAll(Console.ReadLine().Split(), int.Parse);
	static long[] ReadL() => Array.ConvertAll(Console.ReadLine().Split(), long.Parse);
	static void Main()
	{
		Console.SetOut(new System.IO.StreamWriter(Console.OpenStandardOutput()) { AutoFlush = false });
		var h = Read();
		int n = h[0], qc = h[1];
		var a = ReadL();
		var qs = Array.ConvertAll(new bool[qc], _ => Read());

		foreach (var q in qs)
		{
			if (q[0] == 0)
			{
			}
			else if (q[0] == 1)
			{
			}
			else
			{
			}
		}
		Console.Out.Flush();
	}
```

## 累積和 (Cumulative Sum)

```c#
var s = new long[n + 1];
for (int i = 0; i < n; ++i) s[i + 1] = s[i] + a[i];
```

## 2 の冪 (Power)

```c#
var p2 = Enumerable.Range(0, 31).Select(i => 1 << i).ToArray();
var p2 = Enumerable.Range(0, 63).Select(i => 1L << i).ToArray();
```

## b の冪 (Power)

```c#
var p = new long[n + 1];
p[0] = 1;
for (int i = 0; i < n; ++i) p[i + 1] = p[i] * b;
```

## 階乗 (Factorial)

```c#
var f = new long[n + 1];
f[0] = 1;
for (int i = 1; i <= n; ++i) f[i] = f[i - 1] * i;
```

## Fibonacci Sequence

```c#
var f = new long[n + 1];
f[1] = f[0] = 1;
for (int i = 2; i <= n; ++i) f[i] = f[i - 1] + f[i - 2];
```

## 整数をビットフラグに変換

```c#
var fs = new BitArray(new[] { x });
```

## 座標圧縮
y だけ圧縮すれば済むこともあります。

```cs
var xs = rs.Select(r => r[0]).Concat(rs.Select(r => r[2])).Distinct().OrderBy(v => v).ToArray();
var xd = Enumerable.Range(0, xs.Length).ToDictionary(i => xs[i]);
var ys = rs.Select(r => r[1]).Concat(rs.Select(r => r[3])).Distinct().OrderBy(v => v).ToArray();
var yd = Enumerable.Range(0, ys.Length).ToDictionary(i => ys[i]);
```

## 逆写像
`a_i` の値が小さい場合：

```cs
var map = new int[a.Length + 1];
for (int i = 0; i < a.Length; ++i) map[a[i]] = i;
```

## const
const で処理速度を改善できます。

```cs
const long M = 1000000007;
const long M = 998244353;
```

## 出力
Console.WriteLine の呼び出し回数が多い場合は遅くなります。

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

## Typical Contests
- [AtCoder Library Practice Contest](https://atcoder.jp/contests/practice2)
- [AtCoder Typical Contest 001](https://atcoder.jp/contests/atc001)
- [AtCoder Typical Contest 002](https://atcoder.jp/contests/atc002)
- [Chokudai SpeedRun 001](https://atcoder.jp/contests/chokudai_S001)
- [Chokudai SpeedRun 002](https://atcoder.jp/contests/chokudai_S002)
- [Typical DP Contest (2013)](https://atcoder.jp/contests/tdpc)
- [Educational DP Contest (2019)](https://atcoder.jp/contests/dp)
- [ABC 153](https://atcoder.jp/contests/abc153)
- [PAST 201912](https://atcoder.jp/contests/past201912-open)
- [PAST 202004](https://atcoder.jp/contests/past202004-open)
- [PAST 202005](https://atcoder.jp/contests/past202005-open)
