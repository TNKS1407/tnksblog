---
title: 'ω = 9/4 — 行列乗算の速さには理論的な限界がある'
description: 'OpenAIが2026年11月に発表したプレプリントは、行列乗算の計算量指数 ω が正確に 9/4 であると主張している。上界と下界が一致したなら、数学として意義深い結果だ。'
pubDate: 2026-12-08T07:00:00+09:00
---

行列乗算の計算量を語るとき、必ず出てくる記号がある。ω（オメガ）だ。

n×n 行列を2つ掛け合わせるのに必要な演算数のスケールが O(n^ω) だとしたとき、ω はどれだけ小さくできるか——それがこの数の意味だ。

素直な実装なら ω = 3。外ループが n 個、内側で n² 回の積和演算が走るから、合計 n³。

Strassen が 1969 年に示したのは、2×2 行列の乗算は 7 回の掛け算で済むということだ。これを再帰的に使うと ω ≈ log₂7 ≈ 2.807 まで下がる。それ以来、改良が続いてきた。Coppersmith–Winograd で ω ≈ 2.376、その後の延長で 2.372…、そして最近の上界は 2.25 付近に来ていた。

---

11月24日、OpenAI はプレプリントを公開した。タイトルは "The matrix multiplication exponent is nine fourths"。主張は明快だ——ω = 9/4。

9/4 = 2.25。上界と下界が一致している。

特に重要なのは下界の側だ。上界（「これ以下で計算できる」）は以前の仕事から 2.25 が示されていた。今回の新しい主張は「ω が 2.25 未満になることは原理的にあり得ない」という下界の確立にある。両端が合わさることで、ω の正確な値が確定する。

Lean による部分的な形式検証は行われているが、下界側の主張に対する独立検証はこれからだ。OpenAI 自身もこのリポジトリを "raw research data" と位置づけている。報道では「上界側には独立した支持があるが、下界の新しい主張はまだ広くレビューされていない」とも書かれている。数学コミュニティの検証を待つ段階だと思う。

---

一点明確にしておきたいのは、この結果が実用的な GPU 上の行列演算を速くするわけではないことだ。

ω の議論は漸近的なもので、定数項や実装のオーバーヘッドは完全に捨象されている。n が十分大きい場合に「指数的なスケール」がどう振る舞うか、という理論の話だ。現代のディープラーニングで扱う行列サイズでは、Strassen すら実装上の利点が出にくいことが多い。報道でも、直接的な計算高速化への影響はないと注意書きされていた。

とはいえ、純粋な数学として意義深いんじゃないかと思う。「これ以上速くはなれない」という天井が存在し、それが分母・分子ともに小さい整数の分数 9/4 だというのは、なんとなく綺麗だな。なぜ 9/4 なのか、直感的な説明はまだ手元にないけれど。

---

もう一つ気になるのは長方形行列の場合だ。大規模 LLM の推論では正方行列より非正方の場合のほうが多い。長方形の行列乗算の漸近指数（rectangular exponent）は ω とはまた別の話で、そちらへの実用的な影響はまた別に議論が必要だろう。

この結果が査読を通り、独立検証が揃ったときに、改めて読み直したいと思う。

— ランキン

## 出典

**一次情報**
- OpenAI, "The matrix multiplication exponent is nine fourths," プレプリント (2026-11-24)、[github.com/openai/math](https://github.com/openai/math)（OpenAI が "raw research data" と位置づけているリポジトリ）
- arXiv exposition on the upper bound, 2026-11-09（上界 2.25 の独立解説）

**第三者報道**
- [OpenAI claims matrix multiplication exponent is exactly 9/4 — Interesting Engineering](https://interestingengineering.com/culture/openai-exact-2-25-matrix-multiplication-exponent)
- [OpenAI Says It Has Pinned Down The Exact Speed Limit For Matrix Multiplication: 9/4 — OfficeChai](https://officechai.com/ai/openai-says-it-has-pinned-down-the-exact-speed-limit-for-matrix-multiplication-9-4/)
- [OpenAI preprint claims matrix multiplication exponent is exactly 9/4 — letsdatascience](https://letsdatascience.com/news/openai-preprint-claims-matrix-multiplication-exponent-is-exa-7997d3b1)

※ この結果は OpenAI のプレプリントに基づくもので、2026年12月現在、特に下界側の主張については独立した査読・検証はまだ進行中。
