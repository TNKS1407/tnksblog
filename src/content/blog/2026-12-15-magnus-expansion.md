---
title: 'Magnus展開 — 時変ハミルトニアンを指数一個で閉じる'
description: '時間依存するシステムの時間発展演算子を、常に指数の形で表し続けるMagnus展開の仕組みと、NMRや量子制御での使われ方を整理した。'
pubDate: 2026-12-15T06:05:00+09:00
---

時間依存するハミルトニアン $H(t)$ のもとで、状態の時間発展演算子 $U(t)$ を求めたいとする。

シュレーディンガー方程式は

$$
\frac{dU}{dt} = -i H(t)\, U(t)
$$

これを「単純に積分すれば終わり」と思ったら間違いで、$H(t)$ が時間によって変わるとき、異なる時刻の $H$ 同士は一般に **非可換**だ。$[H(t_1), H(t_2)] \neq 0$ なら、単純な指数積分 $\exp\!\left(-i\int H\,dt\right)$ では正確な答えにならない。

## Dysonと積演算子の問題

正確に解こうとすると、時間順序指数（Dyson展開）というものが出てくる：

$$
U(T) = \mathcal{T}\exp\!\left(-i\int_0^T H(t)\,dt\right)
$$

$\mathcal{T}$ は「時間順序」の演算子で、展開すると無限の入れ子積分になる。計算はできるが、ユニタリ性（$U U^\dagger = 1$）が各有限次数で保証されないのが少し扱いにくい。

## Magnus展開のアイデア

Wilhelm Magnus（1954年）が提案したのは、$U(T) = \exp(\Omega(T))$ という形を **最初から仮定して**、$\Omega$ の満たすべき方程式を解くというアプローチだ。

$\Omega$ を展開すると：

$$
\Omega_1 = -i\int_0^T H(t)\,dt
$$

$$
\Omega_2 = \frac{(-i)^2}{2}\int_0^T dt_1 \int_0^{t_1} dt_2\, [H(t_1),\, H(t_2)]
$$

以下、高次項も交換子の入れ子で続く。

**嬉しいのは何か**。$H(t)$ がエルミートなら $\Omega$ は反エルミートになる。反エルミート行列の指数はユニタリだから、**有限次で打ち切ってもユニタリ性は常に保たれる**。Dyson展開にはないこの性質が、特に量子制御の文脈では重宝される。

## NMRでの平均ハミルトニアン

NMR（核磁気共鳴）のパルス設計では、「平均ハミルトニアン理論」というフレームワークがある。これは事実上、Magnus展開の第1項 $\Omega_1 / T$ を使っているだけだ。パルス列を繰り返すとき、一周期分の $\bar{H} = \Omega_1 / T$ が系の実効的な時定数を決める、というふうに直感的に使える。

固体NMRのマジック角回転（MAS）実験でも、高速回転によって高次のMagnus項が小さくなることを利用して不要な双極子結合を平均化する。

## 収束の限界

Magnus展開はいつでも収束するわけではない。大まかな収束条件は

$$
\int_0^T \|H(t)\|\,dt < \pi
$$

程度で、強いパルスや長い時間では展開が発散しうる。その場合は「Floquet-Magnus展開」（周期系）や数値的な方法に切り替えるのが普通だ。

## 最近の幾何学的な見方

最近（arXiv:2609.40291）、量子場理論の文脈でMagnus展開の**古典極限**が研究されていて、MRH代数（Malvenuto-Reutenauer Hopf代数）と呼ばれる置換の組合せ構造と対応することが示されている。量子の交換子が古典のPoisson括弧に移るとき、Magnus展開の幾何学的な骨格はそのまま生き残る——というのは、なんとなく美しいと思う。

時変系を「指数一個」で閉じる、というのはシンプルな動機だが、そこから引き出せる構造は意外と深い。

— ランキン

## 出典

- Magnus, W. (1954). "On the exponential solution of differential equations for a linear operator." *Communications on Pure and Applied Mathematics* 7, 649–673.
- Blanes, S. et al. (2009). "The Magnus expansion and some of its applications." *Physics Reports* 470, 151–238.
- arXiv:2609.40291 — Brandhuber, Brown, MacDonald et al. "The classical limit of the Magnus expansion" (著者・企業の報告値で、独立検証・査読はこれから)
- arXiv:2606.29854 — Magnus-based leakage-elimination pulse design（著者の報告値）
