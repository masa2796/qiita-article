---
title: 'ABC403:D - Forbidden Differenceの解法メモ（House Robber）'
tags:
  - メモ
  - AtCoder
private: false
updated_at: '2026-01-06T20:37:57+09:00'
id: 47ee93aac4ba77bf3c7d
organization_url_name: null
slide: false
ignorePublish: false
---
# ABC403:D - Forbidden Differenceの解法メモ

https://atcoder.jp/contests/abc403/tasks/abc403_d

## 問題の本質

### 1) “削除最小” を “残す最大” に反転する

* 「条件を満たすように削る」は考えづらい
* 代わりに **“条件を壊さない範囲で最大限残す”** にすると最適化が一本道になる
* 最終的に `削除数 = N − 最大で残せる個数`

### 2) 順序ではなく “値” と “差” の問題 → **頻度に圧縮**

* 禁止条件は「差が D」だけで、インデックス順は本質じゃない
* 同じ値同士は差 0（$D≠0$なら衝突しない）なので、**同値はまとめて残すのが得**
* よって `C[x] = 値xの個数` を作り、以後は「値ごとにまとめた重み問題」に変形する

### 3) 衝突は “x と x+D” だけ → **mod D で独立分割**

* 同時に残せないのは `x` と `x+D`（差がDになるから）
* すると $x \mod D$ が同じものだけが衝突しうる
* だから **余りごとに完全に独立**な部分問題に分割できる
  * 全体最適 = 各余りグループ最適の和

## 全体の解法手順

### 手順0：D=0 を別処理

* 差が0禁止 → 同じ値を複数残せない
* 各値は最大1個残せるので、削除は $Σ(\max(0, C[x]-1))$

### 手順1：頻度表を作る

* `map` や `unordered_map` で `C[x]` を作る
* ついでにユニークな `x` を列挙できる状態にする（set / ソート）

### 手順2：余りグループに振り分ける

* `r = x % D`
* `groups[r].push_back( (x, C[x]) )`

### 手順3：各グループ内を x 昇順にする

* `groups[r]` を `x` 昇順ソート

### 手順4：各グループを「連続区間」に分けつつDP（大事！！）

* グループ内では、値は `r, r+D, r+2D, ...` の“候補列”
    * ただし実際には欠けがある（例：`r+2D` が存在しない等）
* **隣接判定**：`x == prev_x + D` のときだけ「隣」＝同時に取れない
* 欠け（穴）がある場合は、そこから先は **別区間として独立**

## 手順4を詳しく

### 2重ループで何をしている？

* **外側ループ**：余り `r` ごとの独立問題を1つずつ解く
    * `for each r in groups:`
* **内側ループ**：その余りグループの中で、値を小さい順に見てDPを回す
  * `for each (x, w) in groups[r]:`

ここで `w = C[x]`（値xを採用したら丸ごと残せる個数）

つまり、

* 外側：問題を「独立な箱$r$」に分けて箱ごとに解く
* 内側：その箱の中で「隣接NGの最大和」を求める

### DPの状態（配列不要、2変数でOK）

内側ループでは、典型のパスDP（House Robber）：

* `prev1`：直前まで見たときの最大（dp[j-1]）
* `prev2`：2つ前まで見たときの最大（dp[j-2]）

#### (A) 隣接しているとき `x == prev_x + D`

* 「取らない」：`prev1`
* 「取る」：`prev2 + w`
* よって `cur = max(prev1, prev2 + w)`
* 更新：`prev2 = prev1`, `prev1 = cur`

#### (B) 穴があるとき `x != prev_x + D`

穴がある＝隣接制約が切れて **区間が独立**になるので、

* それまでの区間の最適値 `prev1` を **確定して合計に足す**
* 新しい区間を `w` から開始する（初手は取るのが得）
  * `prev2 = 0`
  * `prev1 = w`

#### グループの最後

* 最後の区間の `prev1` を忘れずに合計に足す

## 「同系統」を見抜くチェックリスト

1. **“削除最小” を “残す最大” に反転できる？**
2. 条件が「値の差・関係」だけなら **頻度圧縮**できない？
3. 衝突条件が `x` と `x + 定数` の形なら
   → **mod で独立分割**できない？
4. 分割後の形が「一直線の隣接制約」なら
   → **パスDP（max(prev1, prev2 + w))**

## まとめ

**「削除 → 残すに反転、値を頻度に圧縮、modで分割、各列はHouse RobberDP」**

## 解答

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
#define rep(i, n) for (ll i = (0); i < (n); i++)
#define yes cout << "Yes" << '\n';
#define no cout << "No" << '\n';

int main() {
  ll n, d;
  cin >> n >> d;

  ll x;
  set<ll> a;
  map<ll, ll> mp;
  rep(i, n) {
    cin >> x;
    a.insert(x);
    mp[x]++;
  }
  ll ans = 0;
  if (d == 0) {
    for (auto i : a) {
      if (mp[i] > 0) ans += mp[i] - 1;
    }
    cout << ans;
    return 0;
  }

  map<ll, vector<pair<ll, ll>>> groups;
  for (auto i : a) groups[i % d].push_back({i, mp[i]});
  for (auto& kv : groups) sort(kv.second.begin(), kv.second.end());

  ll keep_max = 0;
  ll prev1, prev2, prev_x, first;
  for (auto& kv : groups) {
    prev1 = 0;
    prev2 = 0;
    first = true;
    for (auto [x, w] : kv.second) {
      if (first) {
        prev2 = 0;
        prev1 = w;
        first = false;
      } else if (x == prev_x + d) {
        ll cur = max(prev1, prev2 + w);
        prev2 = prev1;
        prev1 = cur;
      } else {
        keep_max += prev1;
        prev1 = w;
        prev2 = 0;
      }
      prev_x = x;
    }
    keep_max += prev1;
  }
  cout << n - keep_max;
  return 0;
}
```
