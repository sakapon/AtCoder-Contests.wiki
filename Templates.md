- [平面の幅優先探索](https://github.com/sakapon/AtCoder-Contests/blob/contests-2020/CSharp/Contests/ATC002/A2.cs)
- [bit DP](https://github.com/sakapon/AtCoder-Contests/blob/contests-2020/CSharp/PAST/PAST201912/I.cs)

## 2 の冪 (Power)

```c#
var p2 = Enumerable.Range(0, 31).Select(i => 1 << i).ToArray();
var p2 = Enumerable.Range(0, 63).Select(i => 1L << i).ToArray();
```

## 累積和 (Cumulative Sum)

```c#
var s = new long[n + 1];
for (int i = 0; i < n; i++) s[i + 1] = s[i] + a[i];
```

## 階乗 (Factorial)

```c#
var f = new int[n + 1];
f[0] = 1;
for (int i = 1; i <= n; i++) f[i] = i * f[i - 1];
```

## フィボナッチ数列

```c#
var f = new int[n + 1];
f[1] = f[0] = 1;
for (int i = 2; i <= n; i++) f[i] = f[i - 1] + f[i - 2];
```

## 整数をビットフラグに変換

```c#
var fs = new BitArray(new[] { x });
```

## Typical Contests
- [AtCoder Typical Contest 001](https://atcoder.jp/contests/atc001)
- [AtCoder Typical Contest 002](https://atcoder.jp/contests/atc002)
- [Chokudai SpeedRun 001](https://atcoder.jp/contests/chokudai_S001)
- [Chokudai SpeedRun 002](https://atcoder.jp/contests/chokudai_S002)
- [Typical DP Contest (2013)](https://atcoder.jp/contests/tdpc)
- [Educational DP Contest (2019)](https://atcoder.jp/contests/dp)
