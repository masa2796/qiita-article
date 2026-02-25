---
title: 'ABC298:D - Writing a Numeralの解法メモ'
tags:
  - メモ
  - AtCoder
private: false
updated_at: '2026-02-25T21:17:06+09:00'
id: cbb5f91c9ba405eb2ba2
organization_url_name: null
slide: false
ignorePublish: false
---
# ABC298:D - Writing a Numeralの解法メモ

https://atcoder.jp/contests/abc298/tasks/abc298_d

## この問題の本質

* 文字列（数字列）に対して、**末尾に追加 / 先頭を削除 / 値を出力（mod）** を繰り返す問題
* `key=3` のたびに先頭から走査して数を作ると、同じ桁を何度も計算してしまい **累積で O(q^2)** になる
* 重要なのは「数字列そのもの」を毎回作り直すのではなく、
  **“現在の値（mod）” を常に持っておき、クエリごとに O(1) 更新する**こと

## 実装の考え方

常に次を管理する：

1. `cur`：現在の数字列が表す値（mod MOD）
2. `len`：現在の桁数
3. `queue/配列 + head`：先頭の桁 `d` をすぐ取り出せるようにする
  　（vectorでもOK、`head` が先頭インデックス）
4. `pow10[i] = 10^i mod MOD`：先頭削除で使う

## 各クエリの更新式

### 1) 末尾に追加 `key=1 (x)`

数字列を右に1桁ずらして `x` を付ける：
* `cur = (cur * 10 + x) % MOD`
* `len++`
* `que.push_back(x)`

### 2) 先頭を削除 `key=2`

先頭の桁 `d = que[head]` は、値に `d * 10^(len-1)` だけ寄与しているのでそれを引く：
* `sub = (d * pow10[len-1]) % MOD`
* `cur = (cur - sub) % MOD`
* `cur < 0` なら `cur += MOD`
* `head++`, `len--`

### 3) 出力 `key=3`

* `cout << cur << "\n"`

## 最初の実装がTLEする理由

最初は `key=3` のたびに

* `head` から末尾まで全部ループして `num` を再計算していたので、例えば長さが増えていくケースでは

* 1回目：1桁計算
* 2回目：2桁計算
* …
* q回目：q桁計算

合計が `1+2+...+q = O(q^2)` になってTLE

## ACした実装がTLEしない理由

AC版は
* `key=1` も `key=2` も **定数回の計算だけ**（掛け算・足し算・引き算・mod）
* `key=3` も **cur を出すだけ**
つまり全クエリが **O(1)**、合計 **O(q)** で処理できるから

## つまずきポイントのメモ

* `pow10` は `10*i` じゃなくて `10^i`
* `key=2` の引き算は負になり得るし、引く量も `%MOD` するのが安全
* `vector + head` で “pop front” を O(1) にできる（eraseしない）

## 解答

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
using ull = unsigned long long;
#define rep(i, n) for (ll i = (0); i < (n); i++)
#define yes cout << "Yes" << '\n';
#define no cout << "No" << '\n';

ll MOD = 998244353;

int main() {
  ll q;
  cin >> q;
  ll key, head = 0, cur = 1, len = 1;
  vector<ll> que;
  que.push_back(1);
  vector<ll> pow10(q + 1);
  pow10[0] = 1;
  for (ll i = 1; i < q + 1; i++) pow10[i] = pow10[i - 1] * 10 % MOD;
  rep(i, q) {
    cin >> key;
    ll x;
    if (key == 1) {
      cin >> x;
      que.push_back(x);
      cur = (cur * 10 + x) % MOD;
      len++;
    } else if (key == 2) {
      ll sub = (que[head] * pow10[len - 1]) % MOD;
      cur = (cur - sub) % MOD;
      if (cur < 0) cur += MOD;
      head++;
      len--;
    } else if (key == 3) {
      cout << cur % MOD << "\n";
    }
  }
  return 0;
}
```
