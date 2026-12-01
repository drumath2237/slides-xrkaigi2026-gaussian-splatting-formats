---
layout: section
title: 3D Gaussian Splattingとは何か
---

# 3D Gaussian Splatting
# とは何か

---
level: 2
---

<style>
.slidev-layout li{
    font-size: 1.3rem
}
</style>

# よく聞くGaussian Splattingの説明

<br/>

- 広がりを持った点群のようなもの
- 3次元のガウス分布？
- ポリゴンメッシュとは違う3Dデータ

↑これらはあっているけど必要十分な説明にはなっていない  

Gaussian Splattingとは、どんなデータなんだろう？

---
level: 2
layout: two-cols-header
---

# ガウシアンの定義 (カーネル)

::left::

3次元空間上の点$x$におけるガウシアン1つの評価関数$G(x)$は次のようになる


$$
G(x) = \exp \left( - \frac{1}{2} (x-\mu)^{\top} \Sigma^{-1} (x-\mu)  \right)
$$

ここで

$$
\Sigma = MSRR^{\top}S^{\top}M^{\top}
$$

- $G(x)$: カーネル
- $\mu$: ガウシアンの中心（mean）
- $\Sigma$: 共分散行列
- $M,S,R$: それぞれ移動スケール回転行列

::right::

<img src="/images/g_x.png" class="ml-10 mt--10"/>

---
level: 2
layout: two-cols-header
---

# ガウシアンの定義 (輝度値の算出)

::left::

Gaussian Splattingのデータが$N$個の  
ガウシアンを持つとき$i$番目のカーネルを$G_i(x)$

ただし$G_i(x)$はカメラに対して適切にプロジェクションされている（原典での$\Sigma'$への変換）  
またガウシアンはカメラに近い順にソートされている

$i$番目のガウシアンの不透明度を$\alpha$としたとき、  
寄与率$\alpha_i$はこう書ける

$$
\alpha_i  = \alpha G_i(x)
$$

また$i$番目のガウシアンの色を$c_i$としたとき、  
最終的に画面に出力される輝度値$C$はこう書ける

$$
C = \sum_{i \in N}{c_i \alpha_i \prod_{j=1}^{i-1}{(1-\alpha_j)}  }
$$

::right::

<img src="/images/color.png" class="ml-10 mt--10" />

<div class="ml-15">
ボリュメトリックレンダリングにおける<br/>
前方からの輝度・透過度積算のイメージ
</div>

---
level: 2
layout: two-cols-header
---

# ガウシアンの定義 (ガウシアンの色とSH)

::left::

いったん色を$c_i$としたけど、
これはいったい……？

そもそもガウシアンの色は視線方向$(\theta,\phi)$で変わる

球面調和関数（＝SH）$Y_{l,m}(\theta,\phi)$を基底とし、  
係数$a$との線形結合で表せる

$$
c(\theta,\phi) = \sum_{l=0}^{L}\sum_{m=-l}^{l}a_{l,m}Y_{l,m}(\theta,\phi)
$$

ここで

- $l,m$はそれぞれSHの次数と位数
- $a_{l,m}$はSHの係数
- $L$はこのGSデータがサポートするSHの次数

::right::

<img src="/images/sh_1.png" class="ml-15 w-90 rounded-3" />

<div class="ml015">
視線方向に対し、<br/>
1次の球面調和関数が表現できる値のイメージ
</div>

---
level: 2
layout: two-cols-header
---

# SHについての補足

::left::

SHの実態は右のようなものになる（$l=2$まで）

サポートしている次数に応じて、  
それぞれに対応する係数$a_{l,m}$がつく

- $L=0$だと合計1つ
- $L=1$だと合計4つ
- $L=2$だと合計9つ
- $L=3$だと合計16個

$L=0$か$L=3$なケースが多い

$L=0$の場合SHは定数になるので  
視線方向によって変化しない  
（ベース色と解釈できる）

::right::

<div class="mt--25">

$$
\begin{aligned}
Y_{0,0}
&= \frac{1}{2}\sqrt{\frac{1}{\pi}}
\\[6pt]
Y_{1,-1}
&= -\frac{1}{2}\sqrt{\frac{3}{\pi}}y
\\
Y_{1,0}
&= \frac{1}{2}\sqrt{\frac{3}{\pi}}z
\\
Y_{1,1}
&= -\frac{1}{2}\sqrt{\frac{3}{\pi}}x
\\[6pt]
Y_{2,-2}
&= \frac{1}{2}\sqrt{\frac{15}{\pi}}xy
\\
Y_{2,-1}
&= -\frac{1}{2}\sqrt{\frac{15}{\pi}}yz
\\
Y_{2,0}
&= \frac{1}{4}\sqrt{\frac{5}{\pi}}(3z^2-1)
\\
Y_{2,1}
&= -\frac{1}{2}\sqrt{\frac{15}{\pi}}xz
\\
Y_{2,2}
&= \frac{1}{4}\sqrt{\frac{15}{\pi}}(x^2-y^2)
\end{aligned}
$$

</div>

---
level: 2
---

# ここまでのまとめ

<br/>

- 一つのガウシアンは$G(x)$というカーネルが形状を決めている
- カーネルは3次元のガウス分布になっていた
- カーネルに対してopacityの値をかけて寄与率とし  
ガウシアンの色が輝度値に影響する度合いを制御する
- ガウシアンの色は視線方向によって変化し、  
球面調和関数を基底関数として算出される
