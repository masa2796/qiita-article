---
title: 'ABC334:C - Socks 2の解法メモ'
tags:
  - メモ
  - AtCoder
private: false
updated_at: '2026-02-21T09:44:01+09:00'
id: bbd63bf9a45adb667dc0
organization_url_name: null
slide: false
ignorePublish: false
---
# ABC334:C - Socks 2の解法メモ

https://atcoder.jp/contests/abc334/tasks/abc334_c

## 今回の問題の本質

* **靴下は基本2枚ずつ**あるが、入力で与えられた **K色だけが1枚不足**している（= 片方しかない）と考えられる
* 同色ペアは奇妙さ0なので、結局やることは
  **「K個の色 a[]（昇順）を、できるだけペアにして差の合計を最小化」**
* **Kが偶数**なら全部ペアにできる
* **Kが奇数**なら **1つだけ余らせて**残りをペアにする（どれを余らせるかが勝負）

## 「昇順なら隣同士が最適」になる理由

* ソート済みの列で、偶数個をペアにする最小は **(a0,a1),(a2,a3)... の隣同士**
  →　交差する組み合わせより、近いもの同士を組む方が必ず得

## 差分 d を作る発想

* ペアのコストは `a[i+1]-a[i]` の形で出るので、まず
  * `d[i] = a[i+1] - a[i]`（i=0..K-2）
* すると「隣同士ペアの合計」は **dの一部を足し合わせる問題**に変わる
  * 例：`(a0,a1),(a2,a3)` → `d0 + d2`

## 累積和（prefix）を作る発想の手順

1. **候補を全探索したい**（Kが奇数のとき、どれを余らせるか）
2. でも毎回ペアを作って足すと **O(K^2)** で無理
3. そこで「毎回足してるのは d の決まった添字たち」だと気づく
4. **偶数添字のdの累積**と**奇数添字のdの累積**を作れば、
   「ある範囲に含まれるdの和」が **O(1)** で取れる

### 作るもの（境界型）

* `evenPref[t]`：偶数 i < t の d[i] の和
* `oddPref[t]`：奇数 i < t の d[i] の和
  （tは “どこまで見るか” の境界）

## コスト計算の形（Kが奇数）

「a[r] を余らせる」と決めると、残りは自動的に隣同士で組まれる

* `totalOdd = oddPref[K-1]`（奇数添字のdの総和）

### r が偶数のとき

* 左側は `(0,1),(2,3)...` → 偶数添字のdを r より前まで足す
* 右側は “ずれ” で奇数添字のdを r 以降足す

  * `cost = evenPref[r] + (totalOdd - oddPref[r])`

### r が奇数のとき

* 真ん中で `(r-1, r+1)` ができて `d[r-1]+d[r]` が入る

  * `cost = evenPref[r-1] + (d[r-1]+d[r]) + (totalOdd - oddPref[r+1])`

これを r=0..K-1 で最小化（実際は解説の性質で奇数番目だけでもOK）

## 実装の流れ

1. 入力 → a を読む（a は昇順で来る想定）
2. **Kが偶数**なら
   `ans = Σ (a[i+1]-a[i]) (i=0,2,4,...)` で終了
3. **Kが奇数**なら
   * d を作る
   * evenPref / oddPref を作る（サイズ K で境界型）
   * totalOdd を取る
   * r を回して上の式で cost を計算し、ans=min(ans,cost)
4. ans を出力
   （初期値は `1LL<<62` など十分大きく）

## 解答

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
#define rep(i, n) for (ll i = (0); i < (n); i++)
#define yes cout << "Yes" << '\n';
#define no cout << "No" << '\n';

int main() {
  ll n, k;
  cin >> n >> k;
  vector<ll> a(k), d(k - 1);
  rep(i, k) cin >> a[i];
  rep(i, k - 1) d[i] = a[i + 1] - a[i];
  if (k % 2 == 0) {
    ll ans = 0;
    for (ll i = 0; i < k; i += 2) ans += a[i + 1] - a[i];
    cout << ans << "\n";
    return 0;
  }

  vector<ll> even(k), odd(k);
  even[0] = 0, odd[0] = 0;
  rep(i, k - 1) {
    even[i + 1] = even[i] + (i % 2 == 0 ? d[i] : 0);
    odd[i + 1] = odd[i] + (i % 2 == 1 ? d[i] : 0);
  }
  ll totalodd = odd[k - 1];
  ll ans = (1LL << 62);
  rep(r, k) {
    ll cost;
    if (r % 2 == 0) {
      cost = even[r] + (totalodd - odd[r]);
    } else {
      cost = even[r - 1] + d[r - 1] + d[r] + totalodd - odd[r + 1];
    }
    ans = min(ans, cost);
  }
  cout << ans;
  return 0;
}
```
