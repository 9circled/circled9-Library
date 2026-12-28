## 概要
遅延セグ木だと適用できないような作用についても打ち切りをうまくやればいけるやつをそれができるように改造したセグ木

## コード
### 必須ライブラリ
- `vector`

### 本体
```cpp
// https://github.com/9circled/circled9-Library
template <typename M>
struct SegmentTreeBeats {
private:
	using T = typename M::T;
	using F = typename M::F;
	static T op(T a, T b){ return M::op(a, b); }
	static T e(){ return M::e(); }
	static T act(T x, F f, int w){ return M::act(x, f, w); }
	static F comp(F f, F g){ return M::comp(f, g); }
	static F id(){ return M::id(); }
	static bool cut(T x, F f, int w){ return M::cut(x, f, w); }
	static bool tag(T x, F f, int w){ return M::tag(x, f, w); }

	int n, N = 1;
	vector<T> tree;
	vector<F> lazy;
	vector<char> dirty;

	void _push(int k, int w){
		if (!dirty[k]) return;
		int l = 2*k, r = 2*k+1, w2 = w/2;
		dirty[l] = dirty[r] = 1;
		tree[l] = act(tree[l], lazy[k], w2);
		lazy[l] = comp(lazy[k], lazy[l]);
		tree[r] = act(tree[r], lazy[k], w2);
		lazy[r] = comp(lazy[k], lazy[r]);
		dirty[k] = 0;
		lazy[k] = id();
	}

	void _set(int i, T x, int k, int l, int r){
		if (r-l==1){
			tree[k] = x;
			lazy[k] = id();
			dirty[k] = 0;
			return;
		}
		_push(k, r-l);
		int m = (l+r)/2;
		if (i<m) _set(i, x, 2*k, l, m);
		else _set(i, x, 2*k+1, m, r);
		tree[k] = op(tree[2*k], tree[2*k+1]);
	}

	T _get(int i, int k, int l, int r){
		if (r-l==1) return tree[k];
		_push(k, r-l);
		int m = (l+r)/2;
		if (i<m) return _get(i, 2*k, l, m);
		else return _get(i, 2*k+1, m, r);
	}

	void _apply(int a, int b, F f, int k, int l, int r){
		if (r<=a||b<=l||cut(tree[k], f, r-l)) return;
		if (a<=l&&r<=b&&tag(tree[k], f, r-l)){
			tree[k] = act(tree[k], f, r-l);
			lazy[k] = comp(f, lazy[k]);
			dirty[k] = 1;
			return;
		}
		_push(k, r-l);
		int m = (l+r)/2;
		_apply(a, b, f, 2*k, l, m);
		_apply(a, b, f, 2*k+1, m, r);
		tree[k] = op(tree[2*k], tree[2*k+1]);
	}

	T _query(int a, int b, int k, int l, int r){
		if (r<=a||b<=l) return e();
		if (a<=l&&r<=b) return tree[k];
		_push(k, r-l);
		int m = (l+r)/2;
		return op(_query(a, b, 2*k, l, m), _query(a, b, 2*k+1, m, r));
	}

	template <typename C>
	int _max_right(int a, C& check, T& sm, int k, int l, int r){
		if (r<=a) return n;
		if (a<=l){
			if (check(op(sm, tree[k]))){
				sm = op(sm, tree[k]);
				return n;
			}
			if (r-l==1) return l;
		}
		_push(k, r-l);
		int m = (l+r)/2;
		int li = _max_right(a, check, sm, 2*k, l, m);
		if (li!=n) return li;
		return _max_right(a, check, sm, 2*k+1, m, r);
	}

	template <typename C>
	int _min_left(int b, C& check, T& sm, int k, int l, int r){
		if (b<=l) return 0;
		if (r<=b){
			if (check(op(tree[k], sm))){
				sm = op(tree[k], sm);
				return 0;
			}
			if (r-l==1) return r;
		}
		_push(k, r-l);
		int m = (l+r)/2;
		int ri = _min_left(b, check, sm, 2*k+1, m, r);
		if (ri!=0) return ri;
		return _min_left(b, check, sm, 2*k, l, m);
	}

public:
	SegmentTreeBeats(int n, T v=e()) : n(n){
		while (N<n) N *= 2;
		tree = vector<T>(2*N, e());
		lazy = vector<F>(2*N, id());
		dirty = vector<char>(2*N);
		for (int i=0; i<n; i++) tree[i+N] = v;
		for (int i=N-1; i>0; i--) tree[i] = op(tree[2*i], tree[2*i+1]);
	}

	template<typename U>
	SegmentTreeBeats(const vector<U>& A) : n(A.size()){
		while (N<n) N *= 2;
		tree = vector<T>(2*N, e());
		lazy = vector<F>(2*N, id());
		dirty = vector<char>(2*N);
		for (int i=0; i<n; i++) tree[i+N] = T(A[i]);
		for (int i=N-1; i>0; i--) tree[i] = op(tree[2*i], tree[2*i+1]);
	}

	void set(int i, T x){ _set(i, x, 1, 0, N); }

	T get(int i){ return _get(i, 1, 0, N); }

	void apply(int l, int r, F f){ _apply(l, r, f, 1, 0, N); }

	T query(int l, int r){ return _query(l, r, 1, 0, N); }

	template <typename C>
	int max_right(int l, C check){
		if (l==n) return n;
		T sm = e();
		return min(_max_right(l, check, sm, 1, 0, N), n);
	}

	template <typename C>
	int min_left(int r, C check){
		if (r==0) return 0;
		T sm = e();
		return _min_left(r, check, sm, 1, 0, N);
	}
};

struct Monoid {
	using T = /* */;
	using F = /* */;
	static T op(T l, T r){ return /* */; }
	static T e(){ return /* */; }
	static T act(T x, F f, int w){ return /* */; }
	static F comp(F f, F g){ return /* */; }
	static F id(){ return /* */; }
	static bool cut(T x, F f, int w){ return /* */; }
	static bool tag(T x, F f, int w){ return /* */; }
};
```

## 仕様・機能
- `SegmentTreeBeats<モノイドの構造体名>` で構築できます
  - コードそのままだと`SegmentTreeBeats<Monoid>`

### モノイドの構造体について
- 要素の型 (`LT`)
- 要素の演算 (`op`) ：要素を集約する時にどのような演算を行うのか
- 要素の単位元 (`e`) ：演算を行っても値を変化させないような値
- 作用の型 (`LF`)
- 作用の適用 (`act`) ：要素を適用させるときにどのようなことを行うのか
- 作用の合成 (`comp`) ：作用を合成した時にどのようになるのか
- 作用の単位元 (`id`) ：合成しても変わらないような作用
- 打ち切り条件(`cut`) ：作用を適用しても変化なしになるため、探索を打ち切るような条件
- 適用条件(`tag`) ：区間全体に作用が適用できるため、探索を終了するような条件


### モノイド例
<details>
<summary> Add・Chmin・Chmax // 区間和・区間min・区間max </summary>

要素：総和(`sum`)、最小値(`min1`)、2番目の最小値(`min2`)、最小値の個数(`minc`)、最大値(`max1`)、2番目の最大値(`max2`)、最大値の個数(`maxc`)を管理。

作用：加算(`add`)、chminの値(`mn`)、chmaxの値(`mx`)を管理。

```cpp
struct AddChminChmax {
	static constexpr long long INF = 1e18;
	struct T {
		long long sum, min1, min2, minc, max1, max2, maxc;
		T(long long x) : sum(x), min1(x), min2(INF), minc(1), max1(x), max2(-INF), maxc(1) {}
		T(long long sum, long long min1, long long min2, long long minc, long long max1, long long max2, long long maxc) : sum(sum), min1(min1), min2(min2), minc(minc), max1(max1), max2(max2), maxc(maxc) {}
	};
	struct F { long long add, mn, mx; };
	static T op(T l, T r){
		long long mn1, mn2, mnc;
		if (l.min1<r.min1) mn1 = l.min1, mn2 = min(l.min2, r.min1), mnc = l.minc;
		else if (l.min1>r.min1) mn1 = r.min1, mn2 = min(r.min2, l.min1), mnc = r.minc;
		else mn1 = l.min1, mn2 = min(l.min2, r.min2), mnc = l.minc+r.minc;
		long long mx1, mx2, mxc;
		if (l.max1>r.max1) mx1 = l.max1, mx2 = max(l.max2, r.max1), mxc = l.maxc;
		else if (l.max1<r.max1) mx1 = r.max1, mx2 = max(r.max2, l.max1), mxc = r.maxc;
		else mx1 = l.max1, mx2 = max(l.max2, r.max2), mxc = l.maxc+r.maxc;
		return T{l.sum+r.sum, mn1, mn2, mnc, mx1, mx2, mxc};
	}
	static T e(){ return T{0, INF, INF, 0, -INF, -INF, 0}; }
	static T act(T x, F f, int w){
		if (cut(x, f, w)) return x;
		if (f.add!=0){
			x.sum += f.add*w;
			x.max1 += f.add; x.min1 += f.add;
			if (x.max2!=-INF) x.max2 += f.add;
			if (x.min2!=INF) x.min2 += f.add;
		}
		if (x.max1>f.mn){
			x.sum += (f.mn-x.max1)*x.maxc;
			x.max1 = f.mn;
			if (x.min1>f.mn) x.min1 = f.mn;
			else if (x.min2>f.mn) x.min2 = f.mn;
		}
		if (x.min1<f.mx){
			x.sum += (f.mx-x.min1)*x.minc;
			x.min1 = f.mx;
			if (x.max1<f.mx) x.max1 = f.mx;
			else if (x.max2<f.mx) x.max2 = f.mx;
		}
		return x;
	}
	static F comp(F f, F g){
		g.add += f.add;
		if (g.mn!=INF) g.mn += f.add;
		if (g.mx!=-INF) g.mx += f.add;
		g.mn = min(g.mn, f.mn);
		g.mx = min(g.mx, f.mn);
		g.mx = max(g.mx, f.mx);
		g.mn = max(g.mn, f.mx);
		return g;
	}
	static F id(){ return F{0, INF, -INF}; }
	static bool cut(T x, F f, int w){ return f.add==0&&x.max1<=f.mn&&x.min1>=f.mx; }
	static bool tag(T x, F f, int w){ return (x.max2+f.add<f.mn)&&(x.min2+f.add>f.mx); }
};
```

</details>

<details>
<summary> Assign・Div // 区間和・区間min・区間max </summary>

※[`floor`](../../Math/floor.md)が必要です。

要素：総和(`sum`)、最小値(`min1`)、最大値(`max1`)を管理。

作用：更新(`assign`)、除算値(`div`)を管理。

```cpp
struct AssignDiv {
	static constexpr long long INF = 1e18;
	struct T {
		long long sum, min1, max1;
		T(long long x) : sum(x), min1(x), max1(x) {}
		T(long long sum, long long min1, long long max1) : sum(sum), min1(min1), max1(max1) {}
	};
	struct F { long long assign, div; };
	static T op(T l, T r){ return T{l.sum+r.sum, min(l.min1, r.min1), max(l.max1, r.max1)}; }
	static T e(){ return T{0, INF, -INF}; }
	static T act(T x, F f, int w){
		if (cut(x, f, w)) return x;
		if (f.assign!=INF){
			x.sum = f.assign*w;
			x.min1 = x.max1 = f.assign;
		} else if (f.div!=1){
			long long v1 = floor(x.min1, f.div), v2 = floor(x.max1, f.div);
			if (v1==v2){
				x.sum = v1*w;
				x.min1 = x.max1 = v1;
			} else {
				x.sum += (v1-x.min1)*w;
				x.min1 = v1; x.max1 = v2;
			}
		}
		return x;
	}
	static F comp(F f, F g){
		if (f.assign!=INF) return F{f.assign, 1};
		if (g.assign!=INF) return F{floor(g.assign, f.div), 1};
		return F{INF, (g.div>INF/f.div) ? INF : g.div*f.div};
	}
	static F id(){ return F{INF, 1}; }
	static bool cut(T x, F f, int w){
		if (f.assign!=INF) return x.min1==f.assign&&x.max1==f.assign;
		return f.div==1;
	}
	static bool tag(T x, F f, int w){
		if (f.assign!=INF) return true;
		if (floor(x.max1, f.div)==floor(x.min1, f.div)) return true;
		if (x.max1-floor(x.max1, f.div)==x.min1-floor(x.min1, f.div)) return true;
		return false;
	}
};
```

</details>


### 関数
以下は全て0-indexedです。
- `set(i, x)`： $A\lbrack i\rbrack$ を $x$ にする
- `get(i)`： $A\lbrack i\rbrack$ を返す
- `apply(l, r, f)`： 区間 $\lbrack l, r\rparen$ に対して $f$ を作用させる
- `query(l, r)`：区間 $\lbrack l, r\rparen$ に対する演算結果を返す
- `max_right(l, check)`： $l$ を左端として区間 $\lbrack l,x\rparen$ が条件 $check$ を満たす最大の $x$ (なければ $N$)を返す
  - $check$ はラムダ式で定義し、引数としてノードの値を渡す
  - `[&](int val){ return /*判定式*/; }` の形
  - $val$ は区間の合成値を表す。
- `min_left(r, check)`：$r$ を右端として区間 $\lbrack x, r\rparen$ が条件 $check$ を満たす最小の $x$ (なければ $0$)を返す
  - $check$ は↑のと同じ

## 計算量
- 構築： $O(N)$
- `set`・`get`・`apply`・`query`・`max_right`・`min_left`： $O(\log{N})$ 

## 使用例
- [ABC256 Ex - I like Query Problem](https://atcoder.jp/contests/abc256/tasks/abc256_h) - [提出](https://atcoder.jp/contests/abc256/submissions/81561170)