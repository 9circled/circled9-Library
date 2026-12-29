## 概要
文字列 $S$ の連続部分列についてハッシュ値を作るやつ。

## コード
### 必須ライブラリ
- `vector`
- `string`
- `random`

### 本体
```cpp
// https://github.com/9circled/circled9-Library
struct RollingHash {
private:
	static constexpr long long mod = (1LL << 61)-1;
	vector<long long> hash;

	static long long get_base(){
		static long long set_base = []() {
			random_device rd;
			mt19937_64 rng(rd());
			uniform_int_distribution<long long> rand(2, mod-2);
			return rand(rng);
		}();
		return set_base;
	}
	static long long mul(long long a, long long b){
		__uint128_t c = (__uint128_t)a * b;
		long long res = (long long)(c >> 61) + (long long)(c & mod);
		if (res >= mod) res -= mod;
		return res;
	}
	static long long get_pow(int k){
		static vector<long long> p = {1};
		while (p.size()<=k) p.push_back(mul(p.back(), get_base()));
		return p[k];
	}

public:
	struct Hash {
		long long val = 0;
		int len = 0;
		Hash operator+(const Hash& a) const {
			long long res = mul(val, get_pow(a.len))+a.val;
			if (res>=mod) res -= mod;
			return {res, len+a.len};
		}
		Hash& operator+=(const Hash& a){ return *this = *this+a; }
		bool operator==(const Hash& a) const { return val==a.val&&len==a.len; }
		bool operator!=(const Hash& a) const { return !(*this == a); }
		bool operator<(const Hash& a) const { return (val==a.val) ? len<a.len : val<a.val; }
	};	

	template <typename T>
	RollingHash(const T& S){
		long long base = get_base();
		int N = S.size();
		hash.assign(N+1, 0);
		for (int i=0; i<N; i++){
			long long x = ((long long)S[i]%mod+mod)%mod;
			long long val = mul(hash[i], base)+x+1;
			if (val >= mod) val -= mod;
			hash[i+1] = val;
		}
	}
	int size() const { return hash.size()-1; }

	Hash get(int l, int r) const {
		long long res = hash[r] - mul(hash[l], get_pow(r-l));
		if (res < 0) res += mod;
		return {res, r-l};
	}
	static int lcp(const RollingHash& h1, int i, const RollingHash& h2, int j){
		int ok = 0, ng = min(h1.size()-i, h2.size()-j)+1;
		while (ng-ok>1){
			int mid = (ok+ng)/2;
			if (h1.get(i, i+mid)==h2.get(j, j+mid)) ok = mid;
			else ng = mid;
		}
		return ok;
	}
	int lcp(int i, int j) const { return lcp(*this, i, *this, j); }
};
using RHash = RollingHash::Hash;
```

## 仕様・機能
- `RollingHash H(S)` で文字列 $S$ でハッシュ値の初期化をします。
  - 初回実行時に $base$ の値が定められ、以降の計算ではその値を用います。

### ハッシュ値の構造体(`RHash`)
- ハッシュ値`val`と長さ`len`を持ちます。
- 連結は`+`でできます。
- 一致・不一致判定も`==`とか`!=`でできます。

### 関数
- `get(l, r)`： $S\lbrack l, r\rparen$ のハッシュ値を取得します。
- `lcp(i, j)`：ハッシュの $i$ 文字目からと $j$ 文字目から出先頭何も自分が一致するかを求めます。
- `RollingHash::lcp(h1, i, h2, j)`：ハッシュ $\text{h1}$ の $i$ 文字目からとハッシュ $\text{h2}$ の $j$ 文字目からで先頭何文字分が一致するかを求めます。

## 計算量
- 構築：　 $O(|S|)$
- `get`： $O(1)$
- `lcp`： $O(\log{N})$

## 使用例
- [ABC141 E - Who Says a Pun?](https://atcoder.jp/contests/abc141/tasks/abc141_e) - [提出](https://atcoder.jp/contests/abc141/submissions/81752096)
- [ABC284 F - ABCBAC](https://atcoder.jp/contests/abc284/tasks/abc284_f) - [提出](https://atcoder.jp/contests/abc284/submissions/81751992)