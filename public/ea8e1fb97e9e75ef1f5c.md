---
title: 'ABC421:C - Alternatedの解法メモ'
tags:
  - メモ
  - AtCoder
private: false
updated_at: '2026-01-03T15:19:46+09:00'
id: ea8e1fb97e9e75ef1f5c
organization_url_name: null
slide: false
ignorePublish: false
---
# ABC421:C - Alternatedの解法メモ

https://atcoder.jp/contests/abc421/tasks/abc421_c

## 問題の本質

* 操作は **隣接 swap**（= バブルソート的な1マス移動の積み重ね）
* 目的は「条件を満たす最終配置」を作ることだが、**最小回数**を求めたい
* ここで重要なのは
  **隣接swapの最小回数は、“要素の相対順序を保ったまま目的位置へ移すコスト” に一致する**
  という定番事実

## 発想の手順

### 「完成形の候補数」をまず潰す（対称性）

今回の条件「同じ文字が隣り合わない」＋「AとBが同数」だと、完成形は`ABABAB...`　と `BABABA...`の **2通りしかない**。

ここが大事で、完成形が少ないときは、**完成形を固定して、その完成形までの最小コストを数える**という戦略が成立する。

## 「完成形 → 操作回数」を作る考え方

### どの文字を追跡するか決める

`ABAB...` を目標にするなら A の位置は必ず `0,2,4,…（偶数）`になる。

だから「Aだけ」を見れば十分で、下の2つを用意すれば良い。

* `posA`：元の文字列でAが出現する位置列
* `targetA`：目標のAの位置列 

### “順番を保って割り当てる” が最小の理由

A同士は区別できないので、

* 左から1番目のAは、左から1番目の目的地
* 左から2番目のAは、左から2番目の目的地
  …
  と **順番対応**させるのが最小

直感：順番を入れ替える対応（交差）が起きると、互いに追い越す必要が出て隣接swapが増える。

### 最小回数は「距離の総和」になる

隣接swapは「1回で1マス動く」なので、

* i番目のAを `posA[i] → targetA[i]` に動かすコストは `|posA[i]-targetA[i]|`
* 合計が最小swap回数

よって

* `ABAB...` （Aが偶数）の場合
  
```math
cost0=\sum_{i=0}^{N-1}|posA[i]-2i|
]
```

* `BABA...` （Aが奇数）の場合
```math
  cost1=\sum_{i=0}^{N-1}|posA[i]-(2i+1)|
```

答えは `min(cost0, cost1)`

## 実装に落とす手順

1. 文字列を左から走査して `posA` を作る
2. `cost0` を計算（目標 `2*i`）
3. `cost1` を計算（目標 `2*i+1`）
4. `min` を出力
5. `long long` を使う（和が (O(N^2)) になり得る）

計算量は `O(N)`

## 次に同系統が出たときの見分け方

次のキーワードが揃ったらこの型を疑う：

* 操作が **隣接swap**
* 条件を満たす **完成形が少数（固定パターン / 2通り / 数通り）**
* 「最小回数」を聞かれる

### 考え方

1. 完成形候補を列挙（少ないか？）
2. 1つ完成形を固定
3. ある種類の要素だけの `pos` と `target` を作る
4. `Σ|pos-target|` を取る
5. 候補の最小を取る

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
  string s;
  cin >> n >> s;

  vector<ll> posA(n);
  ll index = 0;
  rep(i, n * 2) {
    if (s[i] == 'A') {
      posA[index] = i;
      index++;
    }
  }
  ll cost0 = 0, cost1 = 0;
  rep(i, index) {
    cost0 += abs(posA[i] - 2 * i);
    cost1 += abs(posA[i] - (2 * i + 1));
  }
  cout << min(cost0, cost1);
  return 0;
}
```
