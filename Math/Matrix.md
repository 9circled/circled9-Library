## 概要
行列を定義するやつ。

## コード
### 必須ライブラリ
- `vector`

### 本体
```cpp
// https://github.com/9circled/circled9-Library
template<typename T>
struct Matrix {
	int H, W;
	vector<vector<T>> D;
	Matrix() {}
	Matrix(int h, int w, T x=0) : H(h), W(w), D(h, vector<T>(w, x)) {}
	Matrix(const vector<vector<T>>& d) : H(d.size()), W(d.size() ? d[0].size() : 0), D(d) {}
	vector<T>& operator[](int i){ return D[i]; }
	const vector<T>& operator[](int i) const { return D[i]; }

	static Matrix I(int n){
		Matrix res(n, n);
		for (int i=0; i<n; i++) res[i][i] = 1;
		return res;
	}
	Matrix transpose() const {
		Matrix res(W, H);
		for (int i=0; i<H; i++){
			for (int j=0; j<W; j++){
				res[j][i] = D[i][j];
			}
		}
		return res;
	}

	Matrix& operator+=(const Matrix& A){
		for (int i=0; i<H; i++){
			for (int j=0; j<W; j++){
				D[i][j] += A.D[i][j];
			}
		}
		return *this;
	}
	Matrix& operator-=(const Matrix& A){
		for (int i=0; i<H; i++){
			for (int j=0; j<W; j++){
				D[i][j] -= A.D[i][j];
			}
		}
		return *this;
	}
	Matrix operator+(const Matrix& A) const { return Matrix(*this) += A; }
	Matrix operator-(const Matrix& A) const { return Matrix(*this) -= A; }
	
	Matrix operator*(const Matrix& A) const {
		Matrix res(H, A.W);
		for (int i=0; i<H; i++){
			for (int k=0; k<W; k++){
				for (int j=0; j<A.W; j++){
					res[i][j] += D[i][k]*A[k][j];
				}
			}
		}
		return res;
	}
	Matrix& operator*=(const Matrix& A) { return *this = *this * A; }
	vector<T> operator*(const vector<T>& v) const {
		vector<T> res(H, 0);
		for (int i=0; i<H; i++){
			for (int j=0; j<W; j++){
				res[i] += D[i][j]*v[j];
			}
		}
		return res;
	}
	Matrix& operator*=(const T& k){
		for (int i=0; i<H; i++){
			for (int j=0; j<W; j++){
				D[i][j] *= k;
			}
		}
		return *this;
	}
	Matrix operator*(const T& k) const { return Matrix(*this) *= k; }

	Matrix pow(long long t) const {
		Matrix res = Matrix::I(H);
		Matrix a = *this;
		while (t>0){
			if (t&1) res *= a;
			a *= a;
			t >>= 1;
		}
		return res;
	}

	friend ostream& operator<<(ostream& os, const Matrix& A){
		for (int i=0; i<A.H; i++){
			for (int j=0; j<A.W; j++){
				os << A[i][j] << " ";
			}
			if (i!=A.H-1) os << endl;
		}
		return os;
	}
	friend istream& operator>>(istream& is, Matrix& A){
		for (int i=0; i<A.H; i++){
			for (int j=0; j<A.W; j++){
				is >> A[i][j];
			}
		}
		return is;
	}
};
```

## 仕様・機能
- `Matrix<type> D(H, W, x)`で $H$ 行 $W$ 列の行列を宣言できる。

- `Matrix::I(N)`で $N\times N$ 単位行列を呼べる。
- 各要素には`D[i][j]`としてそのまま代入とかもできる。
- `D.pow(t)`で行列を $t$ 乗できる。

## 計算量
- 大体： $O(HW)$
- 行列同士の掛け算： $O(HW^2)$
- `pow(t)`： $O(H^3\log{t})$

## 使用例