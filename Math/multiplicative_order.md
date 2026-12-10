## 概要
乗法的位数を求めるやつ。
- $A^k\equiv1(\text{mod MOD})$ を満たす最小の正整数 $k$ のこと。

## コード
### 必須ライブラリ
- `numeric`

### 本体（単体）
```cpp
// https://github.com/9circled/circled9-Library
long long multiplicative_order(long long A, long long MOD){
	long long m = MOD;
	A = (A%MOD+MOD)%MOD;
	if (gcd(A, m)!=1) return -1;
	long long D = m;
	for (long long p=2; p*p<=m; p++){
		if (m%p==0){
			D -= D/p;
			while (m%p==0) m /= p;
		}
	}
	if (m!=1) D -= D/m;
	auto pow = [&](long long n) -> long long {
		long long x = A, ret = 1;
		while (n){
			if (n&1) ret = (__int128_t)ret*x%MOD;
			x = (__int128_t)x*x%MOD;
			n >>= 1;
		}
		return ret;
	};
	m = D;
	for (long long p=2; p*p<=m; p++){
		if (m%p==0){
			while (D%p==0&&pow(D/p)==1) D /= p;
			while (m%p==0) m /= p;
		}
	}
	if (m!=1&&D%m==0&&pow(D/m)==1) D /= m;
	return D;
}
```

## 仕様・機能
- `multiplicative_order(A, MOD)`で $A^k\equiv1(\text{mod MOD})$ を満たす最小の正整数 $k$ を計算する。
  - 存在しない場合は`-1`を返す。

## 計算量
- 計算： $O(\sqrt{\text{MOD}}+\log^2{\text{MOD}})$

## 使用例
- [ABC222 G - 222](https://atcoder.jp/contests/abc222/tasks/abc222_g) - [提出](https://atcoder.jp/contests/abc222/submissions/81394987)

<details>
<summary> 式変形メモ </summary>

- 第 $i$ 項： $\frac{10^i-1}{9}\times2$
- $\frac{a}{k}\equiv b(\text{mod }m)\iff a\equiv kb(\text{mod }km)$ 
- $ak\equiv bk(\text{mod }m)\iff a\equiv b(\text{mod }\frac{m}{\gcd(k, m)})$

</details>