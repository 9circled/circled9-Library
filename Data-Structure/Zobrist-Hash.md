## 概要
数列 $A$ の連続部分列についてハッシュ値を作るやつ。

## コード
### 必須ライブラリ
- `vector`
- `random`
- `map`

### 本体
```cpp
// https://github.com/9circled/circled9-Library
struct ZobristHash {
private:
	using u64 = uint64_t;
	vector<u64> hash;

	static u64 get_rng(){
		static mt19937_64 rng(random_device{}());
		return rng();
	}

public:
	static u64 id(const u64& x){
		static map<u64, u64> mp;
		auto it = mp.find(x);
		if (it!=mp.end()) return it->second;
		return mp[x] = get_rng();
	}

	template <typename T>
	ZobristHash(const T& A){
		int N = A.size();
		hash.assign(N+1, 0);
		for (int i=0; i<N; i++){
			hash[i+1] = hash[i]+id(A[i]);
			// hash[i+1] = hash[i]^id(A[i]);
		}
	}

	u64 get(int l, int r) const {
		return hash[r]-hash[l];
		// return hash[r]^hash[l];
	}

	int size() const { return hash.size()-1; }
};
using ZHash = uint64_t;
```

## 仕様・機能
- `ZobristHash H(A)` で数列 $A$ でハッシュ値の初期化をします。
  - このままだと個数も判定に含む、多重集合としてのハッシュ値を求めます。
  - 単なる集合としてハッシュ値を求める場合はコメントアウトの行の方を採用します。

### 関数
- `id(x)`：値 $x$ に対応するハッシュ値を返します。
- `get(l, r)`： $S\lbrack l, r\rparen$ のハッシュ値を取得します。

## 計算量
配列の長さを $N$ 、登場する値の種類数を $M$ とする。
- 構築： $O(N\log{M})$
- `id`： $O(\log{M})$
- `get`： $O(1)$

## 使用例
- [ABC367 F - Rearrange Query](https://atcoder.jp/contests/abc367/tasks/abc367_f) - [提出](https://atcoder.jp/contests/abc367/submissions/81752506)