---
title: 'ABC333:D - Erase Leavesの解法メモ'
tags:
  - メモ
  - AtCoder
private: false
updated_at: '2026-02-20T10:18:41+09:00'
id: ac2ffd8f21a3efdf5860
organization_url_name: null
slide: false
ignorePublish: false
---
# ABC333:D - Erase Leavesの解法メモ

https://atcoder.jp/contests/abc333/tasks/abc333_d

## 問題のポイント

* 1回の操作でできるのは **「葉を1つ削除」**だけ
* **頂点1を削除するには、その時点で頂点1が葉（次数≤1）**になっていないといけない
* 初期で `deg(1) >= 2` なら、頂点1の隣が複数あるので **隣を減らす必要**がある

## 発想の過程（なぜ「1から派生する頂点数」を数えるのか）

1. 木から頂点1を取り除いたと考える（＝「1を跨げない」世界にする）
2. すると残りは、頂点1の隣ごとに分かれた **連結成分（枝の塊）**になる
   → 例：1の隣が v1,v2,v3 なら、成分は「v1側」「v2側」「v3側」の3つ
3. 頂点1を葉にするには、最終的に **隣が1つだけ**残ればいい
   → つまり **成分を1つだけ残して、他は全部消す**のが最短
4. どの成分を残すのが得？
   * 消す回数＝消す頂点数（1回で1頂点）
   * 残す成分が大きいほど、消す頂点が減る
     → **最大サイズの成分を残す**のが最適

## 答えの式

* 頂点1を除いた頂点は `N-1` 個
* 残せる最大成分サイズを `mx` とすると、消す頂点数は `(N-1) - mx`
* その後、頂点1が葉になっているので最後に **1を削除する 1回**
* 合計：`(N-1) - mx + 1 = N - mx`

**答え： `N - mx`**

## 実装の流れ

1. 隣接行列ではなく **隣接リスト** `adj` を作る（Nが大きいので必須）
2. `visited[0] = true` にする
   → DFS/BFS が **頂点1を通って別成分に行かない**ようにする（1を除外）
3. `adj[0]`（頂点1の隣）を順に見て、未訪問なら DFS/BFS で **成分サイズ**を数える
4. その最大値を `mx` にする
5. `cout << N - mx`

## 成分サイズを数えるDFSの要点

* `dfs(x)` は「xを含む未訪問頂点数」を返すように書く：
  * `res=1`（自分を数える）
  * 未訪問の隣だけ `res += dfs(to)`
* `visited` チェックがないと親へ戻って無限ループするので必須

## ありがちなミス

* `vector<vector<ll>> g(n, vector<ll>(n))`（隣接行列）→ メモリで落ちる
* DFSで `if(visited[to]) continue;` を忘れる → 無限再帰
* 成分ごとにサイズをリセットしない（グローバルcnt）→ 値が壊れる
* `mx=-1` 初期化で `n=1` が壊れる → `mx=0` が安全

## 解答

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
using ull = unsigned long long;
#define rep(i, n) for (ll i = (0); i < (n); i++)
#define yes cout << "Yes" << '\n';
#define no cout << "No" << '\n';

vector<vector<ll>> adj;
vector<bool> visited;

ll dfs(ll x) {
  visited[x] = true;
  ll res = 1;
  for (auto to : adj[x]) {
    if (visited[to]) continue;
    res += dfs(to);
  }
  return res;
}

int main() {
  ll n;
  cin >> n;
  ll u, v;
  adj.assign(n, vector<ll>());
  visited.assign(n, false);
  rep(i, n - 1) {
    cin >> u >> v;
    u--, v--;
    adj[u].push_back(v);
    adj[v].push_back(u);
  }
  visited[0] = true;
  ll mx = 0;
  for (auto v : adj[0]) {
    if (!visited[v]) mx = max(mx, dfs(v));
  }
  cout << n - mx;
  return 0;
}
```
