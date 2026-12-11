## 概要
$ f(N, M, A, B)=\sum_{i=0}^{N-1}\bigg\lfloor\frac{Ai+B}{M}\bigg\rfloor$ を計算するやつ。

## コード
### 必須ライブラリ
- なし

### 本体
```cpp
// https://github.com/9circled/circled9-Library
long long floor_sum(long long N, long long M, long long A, long long B){
	long long A1 = A/M, A2 = A%M;
	long long B1 = B/M, B2 = B%M;
	if (A2<0){ A1--; A2 += M; }
	if (B2<0){ B1--; B2 += M; }
	long long S = N*(N-1)/2*A1;
	if (A2==0) return S+B1*N;
	long long K = (A2*(N-1)+B2)/M;
	return S+N*(K+B1)-floor_sum(K, A2, M, M+A2-B2-1);
}
```

## 仕様・機能
- `floor_sum(N, M, A, B)` で $ \sum_{i=0}^{N-1}\bigg\lfloor\frac{Ai+B}{M}\bigg\rfloor$ を計算する。
  - オーバーフローの条件よくわからないのでダメだった時はPythonで書き直して

## 計算量
- 計算： $O(\log {M})$

## 使用例
- [ALPC C - Floor Sum](https://atcoder.jp/contests/practice2/tasks/practice2_c) - [提出](https://atcoder.jp/contests/practice2/submissions/81400793)