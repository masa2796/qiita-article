---
title: 'ABC338:C - Leftover Recipesの解法メモ'
tags:
  - メモ
  - AtCoder
private: false
updated_at: '2026-02-23T08:42:10+09:00'
id: 5edd0f10cfb1f3ff1bbf
organization_url_name: null
slide: false
ignorePublish: false
---
# ABC338:C - Leftover Recipesの解法メモ

https://atcoder.jp/contests/abc338/tasks/abc338_c

## この問題の本質

* 作りたいのは **Aをx人分、Bをy人分** のときの最大値 (x+y)
* ただし材料制約がある：各材料 i について
```math  
  A_i x + B_i y \le Q_i
```
* N≤10 でも、x,y を両方大きく全探索すると範囲がでかくなりがち（Qが最大10^6）

**ポイント：** 
x を固定した瞬間、制約式は **y についての上限**に変わり、y は「最大にするのが常に得」になる。

## なぜ「x固定→y最大」で最適が落ちないのか

x を固定したとき、残り材料は
```math
R_i = Q_i - A_i x
```
この x が可能なら（全部の i で (R_i \ge 0)）、
B は材料 i ごとに
```math
y \le \left\lfloor \frac{R_i}{B_i} \right\rfloor \quad (B_i>0)
```
なので結局
```math
y_{\max}(x)=\min_{i:B_i>0}\left\lfloor \frac{Q_i-A_i x}{B_i} \right\rfloor
```

ここで重要なのは：
* 目的は (x+y) の最大化
* x は固定
* y を小さくする理由がない（制約を満たす範囲で y が大きいほど (x+y) が必ず増える）

つまり、**その x に対して最適な y は常に $y_{\max}(x)$**。
だから全体最適は
```math
\max_{x} ; \left(x + y_{\max}(x)\right)
```
で取れる。

> 直感：x を決めたら「Bは残りで作れるだけ全部作ったほうが合計人数が増えるだけ」なので、最大まで作る一択。

## 実装の流れ

1. **x の探索範囲を決める**

   * A を作れる最大人数
     ```math
     x_{\max}=\min_{i:A_i>0}\left\lfloor \frac{Q_i}{A_i}\right\rfloor
     ```
   * x を 0..x_max で全探索する（最大でも 10^6 程度）

2. **各 x について残り材料を計算**
   * (R_i = Q_i - A_i x)
   * どれか (R_i<0) ならその x はスキップ（実際は x_max の定義で基本起きにくいけど保険）

3. **y_max(x) を求める**
   * y を十分大きい値で初期化（INF）
   * (B_i>0) の材料について
     `y = min(y, R_i / B_i)`（整数除算）

4. **答えを更新**
   * `ans = max(ans, x + y)`

## 計算量の見積もり

* x のループ：最大 (x_{\max} \le 10^6)
* 各 x で N≤10 の min 計算
* 合計：**O(N * x_max) ≈ 10 * 10^6 = 10^7** で余裕

## “気づくポイント”の言語化

* **「2変数最大化」だけど、片方を固定するともう片方が単調に効く**タイプ
* 制約が「資源（材料）」で、目的が「合計個数」だと
  **固定した側の残り資源で、もう片方は“作れるだけ作る”が最適**になりやすい
* なので「片方全探索 → もう片方は貪欲に最大」が定石

## 解答

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
#define rep(i, n) for (ll i = (0); i < (n); i++)
#define yes cout << "Yes" << '\n';
#define no cout << "No" << '\n';

int main() {
  ll n;
  cin >> n;
  vector<ll> q(n), a(n), b(n);
  rep(i, n) cin >> q[i];
  rep(i, n) cin >> a[i];
  rep(i, n) cin >> b[i];

  bool check = true;
  vector<ll> r(n);
  ll x = 0, ans = -1, x_mx = 1e9, b_mx = 1e9;
  rep(i, n) if (a[i] > 0) x_mx = min(x_mx, q[i] / a[i]);
  while (x <= x_mx) {
    rep(i, n) r[i] = q[i] - x * a[i];
    if (check) rep(i, n) if (b[i] != 0) b_mx = min(b_mx, r[i] / b[i]);
    ans = max(ans, x + b_mx);
    x++;
  }
  cout << ans;
  return 0;
}
```
