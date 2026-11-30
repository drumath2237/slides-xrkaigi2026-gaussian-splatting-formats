---
layout: center
---

# 3D Gaussian Splattingとは何か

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
---

# ここまでのまとめ
