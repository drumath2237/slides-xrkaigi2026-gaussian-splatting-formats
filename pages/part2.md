---
layout: section
title: Gaussian Splattingのデータについて
---

# Gaussian Splattingの
# データについて

---
level: 2
---

# 前段の振り返り

<br>

最終的なゴールはこれ

$$
C = \sum_{i \in N}{c_i \alpha_i \prod_{j=1}^{i-1}{(1-\alpha_j)}  }
$$

<v-clicks depth="3">

- これには __寄与率$\alpha_i$__ と __色$c_i$__ が必要
  - $\alpha_i$には __カーネル$G_i(x)$__ と __不透明度$\alpha$__ が必要
    - $\alpha$には$\Sigma$( __TRS行列__ からなる共分散行列)が必要
  - $c_i$には __SH係数$a_{i,l,m}$__ が必要

</v-clicks>

---
level: 2
---

# 3DGSに必要なデータ

<br/>

ひとつのガウシアンを構成するデータは

- Position
- Rotation
- Scale
- Opacity
- SH係数
  - SH0 (, SH1, SH2, SH3, ...)


---
level: 2
---

# 1つのガウシアンのデータ（詳細版）

<br/>

|名前|データ型|データの個数|
|:---|:---|:---|
|Positoin|ベクトル|3|
|Rotation|クオータニオン|4|
|Scale|ベクトル|3|
|Opacity|浮動小数点数|1|
|SH0係数|色|3|
|SH1係数|色x3|3 x 3 = 9|
|...|...|...|

---
level: 2
---

# ガウシアン1つのデータサイズを見積もる

<br/>

先ほどのデータの個数を合計すると

SHを0次までとした場合  
3+4+3+1+(1*3) = __14個__ の数値データ

SHを3次までサポートすると  
14+(15*3) = __59個__ の数値データ

例えば`float`型でこれらを保存すると  
- 14 * 4 byte = 56 byte
- 59 * 4 byte = 236 byte

例えばスプラット数600万のデータであれば1.4GBくらいのデータ  
公式サンプルの`bicycle`のサイズってこれくらい？

<img src="/images/bicycle.png" class="ml-120 mt--90 w-100"/>

---
level: 2
---

# ここまでのまとめ

<br/>

- Gaussian Splattingの基本データとして
  - Position, Rotation, Scale, Opacity, SH係数
  - があることを確認した
- SH3まで含めると顕著にデータサイズの増加がみられた
