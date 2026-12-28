## 概要
一次関数を挿入してある $x$ を与えたときに最大値を求めるやつ

## コード
### 必須ライブラリ
- `vector`
- `set`

### 本体
```cpp
// https://github.com/9circled/circled9-Library
template<typename T>
struct CHT {
private:
	static constexpr T INF = is_floating_point_v<T> ? numeric_limits<T>::infinity() : numeric_limits<T>::max();
	struct Line {
		T a, b;
		mutable T p;
	};
	struct Comp {
		using is_transparent = void;
		bool operator()(const Line& l, const Line& r) const { return l.a<r.a; }
		bool operator()(const Line& l, T x) const { return l.p<x; }
		bool operator()(T x, const Line& r) const { return x<r.p; }
	};
	set<Line, Comp> s;
	using iter = typename set<Line, Comp>::iterator;
	T div(T x, T y) const {
		if constexpr (is_floating_point_v<T>) return x/y;
		else return x/y-((x^y)<0&&x%y);
	}
	bool isect(iter x, iter y){
		if (y==s.end()){
			x->p = INF;
			return false;
		}
		x->p = div(x->b - y->b, y->a - x->a);
		return x->p >= y->p;
	}

public:
	CHT(){}
	CHT(const vector<pair<T, T>>& A){
		for (auto [a, b] : A){ add(a, b); }
	}

	void add(T a, T b){
		auto [y, ins] = s.insert(Line{a, b, 0});
		if (!ins){
			if (y->b >= b) return;
			y = s.insert(s.erase(y), Line{a, b, 0});
		}
		auto z = next(y), x = y;
		while (isect(y, z)) z = s.erase(z);
		if (x!=s.begin()&&isect(--x, y)) isect(x, y=s.erase(y));
		while ((y=x)!=s.begin()&&(--x)->p >= y->p) isect(x, s.erase(y));
	}
	T max(T x) const {
		if (s.empty()) return -INF;
		auto l = s.lower_bound(x);
		return l->a * x + l->b;
	}
};
```

## 仕様・機能
- `CHT cht;` で初期化できます。

### 関数
- `add(a, b)`：一次関数 $ax+b$ を追加します。
- `max(x)`：存在する一次関数に $x$ を代入した時における最大値を返します。

## 計算量
- `add(a, b)`：償却 $O(\log{N})$
- `max(x)`： $O(\log{N})$

## 使用例
- [COLOCON2018-Final C - スペースエクスプローラー高橋君](https://atcoder.jp/contests/colopl2018-final-open/tasks/colopl2018_final_c) - [提出](https://atcoder.jp/contests/colopl2018-final-open/submissions/81520069)