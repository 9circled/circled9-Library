## 概要
グラフの最大流を求めるやつ。

## コード
### 必須ライブラリ
- `vector`
- `queue`

### 本体
```cpp
// https://github.com/9circled/circled9-Library
struct Dinic {
	struct Edge {
		int to;
		long long cap;
		int rev;
	};
	vector<vector<Edge>> G;
	vector<int> lev, idx;

	Dinic(int n) : G(n), lev(n), idx(n) {}

	void add(int from, int to, long long cap){
		int fs = G[from].size(), ts = G[to].size();
		if (from==to) ts++;
		G[from].emplace_back(to, cap, ts);
		G[to].emplace_back(from, 0, fs);
	}

	bool bfs(int s, int t){
		fill(lev.begin(), lev.end(), -1);
		lev[s] = 0;
		queue<int> que;
		que.push(s);
		while (que.size()){
			int v = que.front();
			que.pop();
			for (const auto& e : G[v]){
				if (e.cap>0 && lev[e.to]==-1){
					lev[e.to] = lev[v]+1;
					que.push(e.to);
				}
			}
		}
		return lev[t]!=-1;
	}

	long long dfs(int v, int t, long long lim){
		if (v == t) return lim;
		for (int &i = idx[v]; i<G[v].size(); i++){
			Edge &e = G[v][i];
			if (e.cap==0 || lev[e.to]!=lev[v]+1) continue;
			long long f = dfs(e.to, t, min(lim, e.cap));
			if (f==0) continue;
			e.cap -= f;
			G[e.to][e.rev].cap += f;
			return f;
		}
		return 0;
	}

	long long max_flow(int s, int t){
		long long ret = 0;
		while (bfs(s, t)){
			fill(idx.begin(), idx.end(), 0);
			long long f;
			while ((f = dfs(s, t, 1e18))>0) ret += f;
		}
		return ret;
	}
};
```

## 仕様・機能
- `Dinic G(N)` で頂点数 $N$ のDinic法を計算するグラフを構築できます。

### 関数
- `add(i, j, c)`：頂点 $i$ から頂点 $j$ に容量 $c$ の辺を張る。
- `max_flow(s, t)`：頂点 $s$ から頂点 $t$ への最大流を求める。

## 計算量
頂点数 $V$ ・辺の数 $E$ として、
- `add`： $O(1)$
- `max_flow`： 基本 $O(V^2E)$
  - 単位ネットワークの時は $O(E\sqrt{V})$

## 使用例