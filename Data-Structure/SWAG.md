## 概要
集約クエリができるキューみたいなやつ

## コード
### 必須ライブラリ
- `vector`

### 本体
```cpp
// https://github.com/9circled/circled9-Library
template <typename M>
struct SWAG {
private:
	using T = typename M::T;
	static T op(const T& a, const T& b){ return M::op(a, b); }
	static T e(){ return M::e(); }
	vector<pair<T, T>> fr, ba;

	void adj(bool f){
		vector<T> vals;
		int fs = fr.size(), bs = ba.size();
		for (int i=fs-1; i>=0; i--) vals.push_back(fr[i].first);
		for (int i=0; i<bs; i++) vals.push_back(ba[i].first);
		int mid = (f) ? (fs+bs+1)/2 : (fs+bs)/2;
		fr.clear(); ba.clear();
		for (int i=mid-1; i>=0; i--){
			if (fr.empty()) fr.emplace_back(vals[i], vals[i]);
			else fr.emplace_back(vals[i], op(vals[i], fr.back().second));
		}
		for (int i=mid; i<fs+bs; i++){
			if (ba.empty()) ba.emplace_back(vals[i], vals[i]);
			else ba.emplace_back(vals[i], op(ba.back().second, vals[i]));
		}
	}

public:
	SWAG(){}
	SWAG(const vector<T>& A){
		for (int i=0; i<A.size(); i++) push_back(A[i]);
	}
	int size() const { return fr.size()+ba.size(); }
	bool empty() const { return fr.empty()&&ba.empty(); }
	void clear(){ fr.clear(); ba.clear(); }
	T front() const { return (!fr.empty()) ? fr.back().first : ba.front().first; }
	T back() const { return (!ba.empty()) ? ba.back().first : fr.front().first; }

	void push_back(const T& x){
		if (ba.empty()) ba.emplace_back(x, x);
		else ba.emplace_back(x, op(ba.back().second, x));
	}
	void push_front(const T& x){
		if (fr.empty()) fr.emplace_back(x, x);
		else fr.emplace_back(x, op(x, fr.back().second));
	}
	void pop_front(){
		if (fr.empty()) adj(true);
		fr.pop_back();
	}
	void pop_back(){
		if (ba.empty()) adj(false);
		ba.pop_back();
	}
	T fold() const {
		if (fr.empty()&&ba.empty()) return e();
		if (fr.empty()) return ba.back().second;
		if (ba.empty()) return fr.back().second;
		return op(fr.back().second, ba.back().second);
	}
};

struct Monoid {
	using T = /* */;
	static T op(T l, T r){ return /* */; }
	static T e(){ return /* */; }
};
```

## 仕様・機能
- `SWAG<モノイドの構造体名>` で構築できます
  - コードそのままだと`SWAG<Monoid>`

### モノイドの構造体について
- 要素の型 (`ST`)
- 演算 (`op`) ：要素を集約する時にどのような演算を行うのか
- 単位元 (`e`) ：演算を行っても値を変化させないような値

例：非負整数int型区間最大値
```cpp
struct MAX {
	using T = int;
	static T op(T l, T r){ return max(l, r); }
	static T e(){ return 0; }
};
// SWAG<MAX>
```

### 関数
- `size()`：SWAGに格納されている数を返します。
- `empty()`：SWAGが何も格納されていないかを返します。
- `clear()`：SWAGをクリアします。
- `front()`：SWAGの先頭要素を返します。
- `back()`：SWAGの末尾要素を返します。
- `push_back(x)`：SWAGの末尾に $x$ を追加します。
- `push_front(x)`：SWAGの先頭に $x$ を追加します。
- `pop_front()`：SWAGの先頭要素を削除します。
- `pop_back()`：SWAGの末尾要素を削除します。
- `fold()`：SWAG内で集約クエリを行います。

## 計算量
- `SWAG()`： $O(1)$
- `SWAG(A)`： $O(|A|)$
- `size`・`empty`・`front`・`back`・`fold`： $O(1)$ 
- `push_back`・`push_front`・`pop_front`・`pop_back`： 償却 $O(1)$
- `clear`： $O(N)$

## 使用例