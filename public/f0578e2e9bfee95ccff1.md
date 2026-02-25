---
title: 'BC312:C - Invisible Hand解法メモ'
tags:
  - メモ
  - AtCoder
private: false
updated_at: '2026-01-19T20:44:47+09:00'
id: f0578e2e9bfee95ccff1
organization_url_name: null
slide: false
ignorePublish: false
---
# ABC312:C - Invisible Hand解法メモ

https://atcoder.jp/contests/abc312/tasks/abc312_c

## 問題の本質

価格 (X) を決めると

* 売り手人数 $S(X)={A_i \le X }$ は **Xを上げるほど増える（単調増加）**
* 買い手人数 $T(X)={B_i \ge X}$ は **Xを上げるほど減る（単調減少）**

求めたいのは **最小の $X$ で $S(X)\ge T(X)$**。

ここで重要なのは **答えが必ずしも (A) の要素とは限らない**こと。

「$X=B_{\max}+1$」が最小解になることがある（$X$ を1上げた瞬間に買い手が0になり、条件が成立する）。

## 二分探索に至る発想

1. 「最小の$X$」を探している
2. しかも条件 $S(X)\ge T(X)$ は
   * Xが小さいと **不成立**になりやすい
   * Xを大きくすると **成立**しやすくなる
3. つまり「不成立 → 成立」に **1回だけ切り替わる**（単調性）
4. こういう「境界の最小値」を探す典型が **二分探索**

## 実装の手順

### 1) ソート

* `sort(a)`, `sort(b)`

### 2) 判定関数を作る（mid が成立するか）

* 売り手：`S = upper_bound(a, mid) - a.begin()`（≤mid の個数）
* 買い手：`T = b.end() - lower_bound(b, mid)`（≥mid の個数）
* `S >= T` なら成立（OK）

`upper_bound` は「midより大きい最初の場所」→ そこまでが「≤mid」の個数
`lower_bound` は「mid以上が最初に出る場所」→ そこから最後までが「≥mid」の個数

### 3) 二分探索の範囲を決める

* `lo`：**不成立側**（例：0）
* `hi`：**成立側**（例：`max(maxA, maxB) + 1`）

`hi` は「十分大きいと買い手が0になる」ので必ず成立、という作り。

### 4) 境界を詰めるループ

* `while (hi - lo > 1)`
  * `mid = (lo + hi) / 2`
  * もし `mid` が成立 → `hi = mid`（もっと小さくできないか探す）
  * 不成立 → `lo = mid`（もっと大きくしないとダメ）

## 最後に `hi` を出力する理由

この二分探索は「境界を挟む2点」を常に保ちます：

* `lo` は **最後まで不成立**
* `hi` は **最後まで成立**

ループが終わる `hi - lo == 1` の状態では
**不成立の最大が lo、成立の最小が hi** になっているので、欲しい「最小の成立値」は `hi`。

## 解答

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
#define rep(i, n) for (ll i = (0); i < (n); i++)
#define yes cout << "Yes" << '\n';
#define no cout << "No" << '\n';

int main() {
  ll n, m;
  cin >> n >> m;
  vector<ll> a(n), b(m);
  rep(i, n) cin >> a[i];
  rep(i, m) cin >> b[i];
  sort(a.begin(), a.end());
  sort(b.begin(), b.end());
  ll lo = 0, hi = max(a[n - 1], b[m - 1]) + 1;

  while (hi - lo > 1) {
    ll mid = (lo + hi) / 2;
    ll s = upper_bound(a.begin(), a.end(), mid) - a.begin();
    ll t = b.end() - lower_bound(b.begin(), b.end(), mid);
    if (s >= t) {
      hi = mid;
    } else {
      lo = mid;
    }
  }
  cout << hi;
  return 0;
}
```
