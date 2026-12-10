

## 概要
オイラーのトーシェント関数 $\varphi(N)$ を求めるやつ。
- $1$ 以上 $N$ 以下の整数のうち、 $N$ と互いに素である整数の個数。

## コード
### 必須ライブラリ
- なし

### 本体（単体）
```cpp
// https://github.com/9circled/circled9-Library
long long totient(long long N){
	long long ret = N;
	for (long long p=2; p*p<=N; p++){
		if (N%p==0){
			ret -= ret/p;
			while (N%p==0) N /= p;
		}
	}
	if (N!=1) ret -= ret/N;
	return ret;
}
```

### 本体（一括）
```cpp
// https://github.com/9circled/circled9-Library
vector<int> totient_table(int N){
	vector<int> ret(N+1);
	for (int i=1; i<=N; i++) ret[i] = i;
	for (int p=2; p<=N; p++){
		if (ret[p]==p){
			for (int q=p; q<=N; q+=p){
				ret[q] -= ret[q]/p;
			}
		}
	}
	return ret;
}
```

## 仕様・機能
- `totient(N)`で $\varphi(N)$ を計算する。
- `totient_table(N)`で $N$ までの整数 $x$ について $\varphi(x)$ を計算した配列を返す。

## 計算量
- `totient(N)`： $O(\sqrt{N})$
- `totient_table(N)`： $O(N\log{\log{N}})$

## 使用例