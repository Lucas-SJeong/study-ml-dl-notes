# Chapter 2. Preliminaries (기초)

*Dive into Deep Learning (D2L)* Chapter 2의 TensorFlow 실습 노트북과 핵심 개념·Q&A 정리 노트입니다.

## 목차

| 절 | 주제 | 실습 노트북 | 개념 정리 노트 | 핵심 키워드 |
| :-: | :--- | :---: | :---: | :--- |
| **2.1** | Data Manipulation (데이터 조작) | [`2.1.ipynb`](./2.1.ipynb) | [`2.1-data-manipulation.md`](./2.1-data-manipulation.md) | `tf.Tensor` vs `tf.Variable`, `tf.concat`, Broadcasting |
| **2.2** | Data Preprocessing (데이터 전처리) | [`2.2.ipynb`](./2.2.ipynb) | [`2.2-data-preprocessing.md`](./2.2-data-preprocessing.md) | CSV 생성/로드, `pd.get_dummies`, `fillna`, `.to_numpy()` 차원 |
| **2.3** | Linear Algebra (선형대수학) | [`2.3.ipynb`](./2.3.ipynb) | [`2.3-linear-algebra.md`](./2.3-linear-algebra.md) | `Order`/`Rank`/`Dimension`, `axis` 축소, `keepdims=True`, `cumsum`, $\mathbf{a}^\top\mathbf{b}$ vs $\odot$, Norms |
| **2.4** | Calculus (미적분) | [`2.4.ipynb`](./2.4.ipynb) | [`2.4-calculus.md`](./2.4-calculus.md) | 수치 미분 극한, 도함수 vs 접선의 방정식, `plot` 시각화 |
| **2.5** | Automatic Differentiation (자동 미분) | [`2.5.ipynb`](./2.5.ipynb) | [`2.5-automatic-differentiation.md`](./2.5-automatic-differentiation.md) | `tf.GradientTape`, 다변수·행렬 미분, `tf.stop_gradient`, 제어문 역전파 원리 |
| **2.6** | Probability and Statistics (확률과 통계) | [`2.6.ipynb`](./2.6.ipynb) | [`2.6-probability.md`](./2.6-probability.md) | `tfd.Multinomial`, 대수의 법칙, $P(A)$ vs $P(X=x)$ vs $P(X)$, 결합확률 $P(X,Y)$ |
