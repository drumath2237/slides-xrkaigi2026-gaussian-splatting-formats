---
layout: section
title: 様々なGaussian Splattingのファイルフォーマット
---

# 様々なGaussian Splattingの
# ファイルフォーマット

---
level: 2
layout: center
---

アンケート:

# どんなファイルフォーマットを
# 使ったことがありますか？


---
level: 2
layout: two-cols-header
---

そもそも
# ファイルフォーマットとは

<br/>

::left::

- データをどのように格納するか定めた規格
- 例）
  - JPEG（画像）
  - MP4（動画）
  - glTF（3Dモデル）
- フォーマットによって達成したい目標は様々
  - 確認容易性（ヒューマンリーダブル）
  - 圧縮率
  - 効率的な読み出し・書き出し

以降「フォーマット」と表記したものはファイルフォーマットを指します

::right::

大きく分けて  
テキスト（ASCII）形式とバイナリ形式と2種類

Gaussian Splattingのようなデータであれば  
基本的にバイナリ

<img src="/images/files.png" class="w-85 ml-10 mt-10" />

---
level: 2
---

# これから見ていくフォーマット

<br/>

- 古典フォーマット系
  - PLY(.ply)
  - SPLAT(.splat)
- モダン系
  - SPZ(.spz)
  - SOG(.sog)
  - RAD(.rad)
- コンテナ・その他系
  - LCC(.lcc/.lcc2)
  - glTF(.glb)

※分類は私のオリジナルです

---
level: 2
layout: two-cols
---

# PLY(.ply)

<br/>

- 原典の論文でも使用されたフォーマット
- 一番古く、有名なフォーマットなのではないか
- 既存の汎用3Dフォーマットを転用したもの
  - 点群にはよく使われるけど3DGS専用ではない
- 愚直に数値データを詰めていくので  
データが大きくなりがち
- ASCIIとBinaryで選べるが、  
基本的にはBinaryを選ぶ

[^1]: 3D Gaussian Splatting for Real-Time Radiance Field Rendering

::right::

PLYヘッダの例

```sh
ply
format binary_little_endian 1.0
element vertex 270335
property float x
property float y
property float z
property float f_dc_0
property float f_dc_1
property float f_dc_2
property float f_rest_0
property float f_rest_1
property float f_rest_2
...
property float f_rest_43
property float f_rest_44
property float opacity
property float scale_0
property float scale_1
property float scale_2
property float rot_0
property float rot_1
property float rot_2
property float rot_3
end_header
```

---
level: 2
layout: two-cols-header
---

# SPLAT(.splat)

::left::

- おそらく[antimatter15/splat](https://github.com/antimatter15/splat)で初めて使われた
- 2023年からWeb実装があり、古株なフォーマット
- シンプルながらに洗練されていて、使いやすい
- RGBAはSH0係数ではなく計算済みの色で  
8bitに圧縮
- クオータニオンの各成分も8bitに圧縮
- 全体が32byteに収まっている
  - パディングもヘッダもない
  - ファイルサイズを32で割ればスプラット数
- デメリットとして**1次以降のSHは非サポート**

::right::

<img src="/images/splat_layout.png" />

---
level: 2
---

# SPZ(.spz)

---
level: 2
---

# SOG(.sog)

---
level: 2
---

# LCC(.lcc/.lcc2)

---
level: 2
---

# glTF(.glb)
