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
	static T op(T a, T b){ return M::op(a, b); }
	static T e(){ return M::e(); }
	vector<pair<T, T>> fr, ba;

public:
	SWAG(){}
	SWAG(const vector<T>& A){
		for (int i=0; i<A.size(); i++) push(A[i]);
	}
	int size(){ return fr.size()+ba.size(); }
	bool empty(){ return fr.empty()&&ba.empty(); }
	void clear(){ fr.clear(); ba.clear(); }
	T front(){ return (!fr.empty()) ? fr.back().first : ba.front().first; }
	T back(){ return (!ba.empty()) ? ba.back().first : fr.front().first; }

	void push(T x){
		if (ba.empty()) ba.emplace_back(x, x);
		else ba.emplace_back(x, op(ba.back().second, x));
	}
	void pop(){
		if (fr.empty()){
			while (!ba.empty()){
				T v = ba.back().first; ba.pop_back();
				if (fr.empty()) fr.emplace_back(v, v);
				else fr.emplace_back(v, op(v, fr.back().second));
			}
		}
		fr.pop_back();
	}
	T fold(){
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
- `push(x)`：SWAGの末尾に $x$ を追加します。
- `pop()`：SWAGの先頭要素を削除します。
- `fold()`：SWAG内で集約クエリを行います。

## 計算量
- `SWAG()`： $O(1)$
- `SWAG(A)`： $O(|A|)$
- `size`・`empty`・`front`・`back`・`push`・`pop`・`fold`： $O(1)$ 
- `clear`： $O(N)$

## 使用例