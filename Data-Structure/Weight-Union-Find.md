## 概要
重み付きの動的な頂点同士の連結判定ができるやつ。

## コード
### 必須ライブラリ
- `vector`

### 本体
```cpp
// https://github.com/9circled/circled9-Library
template<typename T>
struct WeightUnionFind {
	vector<int> parent;
	vector<T> dist;

	WeightUnionFind(int N) : parent(N, -1), dist(N) {}
	
	int root(int x){
		if (parent[x]<0) return x;
		int r = root(parent[x]);
		dist[x] += dist[parent[x]];
		return parent[x] = r;
	}
	T weight(int x){
		root(x);
		return dist[x];
	}
	bool unite(int x, int y, T w) {
		w += weight(x), w -= weight(y);
		x = root(x); y = root(y);
		if (x == y) return false;
		if (parent[x]>parent[y]){
			swap(x, y);
			w = -w;
		}
		parent[x] += parent[y];
		parent[y] = x;
		dist[y] = w;
		return true;
	}
	int size(int x){ return -parent[root(x)]; }
	bool same(int x, int y){ return root(x) == root(y); }
	T diff(int x, int y){ return weight(y)-weight(x); }
	bool valid(int x, int y, T w){ return !same(x, y)||diff(x, y)==w; }
};
```

## 仕様・機能
- `WeightUnionFind<int> uf(N)` で頂点数 $N$ のint型の重み付きUnion-Findを構築できます。

### 関数
- `root(x)`：頂点 $x$ の代表根を返す。
- `weight(x)`：頂点 $x$ の、代表根からの重みを返す。
- `unite(x, y, w)`：頂点 $x$ と頂点 $y$ を重み $w$ で繋ぐ。返り値として繋げたかを返す。
- `size(x)`：頂点 $x$ の属する連結成分の大きさを返す。
- `same(x, y)`：頂点 $x$ と頂点 $y$ が同じ連結成分に属するかを判定する。
- `diff(x, y)`：頂点 $x$ と頂点 $y$ の重みの差を返す。（同じ代表根を持たない場合は不定値）
- `valid(x, y, w)`：頂点 $x$ と頂点 $y$ と重み $w$ に矛盾がないかを返す。具体的には違う代表根であるか同じ代表根で重みが一致するか。

## 計算量
- 構築： $O(N)$
- 全部：償却 $O(\alpha(N))$

## 使用例
- [ABC087 D - People on a Line](https://atcoder.jp/contests/abc087/tasks/arc090_b) - [提出](https://atcoder.jp/contests/abc087/submissions/77459896)