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
layout: two-cols-header
---

# SPZ(.spz)

::left::

- Niantic Spatialが仕様策定をリード
- Scaniverseで使えることにより普及
  - 主要なエコシステムでのサポート
  - glTF拡張の提案も進んでいる
- 3DGSにおけるJPEGを謳っており  
SPLATよりもさらに洗練

[nianticlabs/spz](https://github.com/nianticlabs/spz)にて仕様が公開されているほか  
C++, Web(wasm), Python実装も含まれている

2026年5月にはv4が発表され  
大胆なデータ構造の変更が起きた

::right::

<img src="/images/racoon.png" class="ml-5 mt--5"/>

<div class="ml-5">
    
公式サンプルの`racoonfamily`

</div>

---
level: 2
layout: two-cols
---

# SPZ ~v3

<br/>

v1~v3までは小さめだが圧縮効率に効くアプデ

- 各データのエンコード
  - Positionは24bitに圧縮
  - ScaleやRotationの各要素も8bitに圧縮
    - 対数スケールで保持したりRotの詰め方に工夫あり
  - Opacity・Color・SHも8bitに圧縮

最後にGzip圧縮をかける

SPLATとは違い、  
splat単位ではなくデータ型ごとに詰める  
→Gzip圧縮効率が良くなる

::right::

# SPZ 4

<div class="ml-5">

2026年5月に[公式ブログ](https://www.nianticspatial.com/blog/spz4)にてv4が発表

v3までとはガラッと中身が変わっているので注意

GzipでなくZstandardを採用し  
各データをフレームに分割  
→各フレームを **並列デコードできるようになった**

プレーンテキストヘッダーを採用  
→メタデータが圧縮データの外に出てきた

ベンダー拡張が可能になった  
3DGSではなかなか見ない特徴  
Adobeの拡張が追加されているのが多い

（SHが4次までサポートされているのも面白い）

</div>

---
level: 2
layout: two-cols-header
---

# SOG(.sog)

::left::

PlayCanvas(SuperSplat)が仕様策定をリード

エンコード方式が”イカツい”

- WebPの高度な圧縮技術を利用
- WebP圧縮がかかりやすいように2次元ソート（PLASアルゴリズム）
- 各データを順番にWebP画像のピクセルとして記録
  - positionは16bit非負整数にエンコードして上下8bitで画像を分割
  - scaleやrot、colorは8bitに圧縮
  - 圧縮の際にcodebook方式を使うことで線形補完よりも綺麗になる
  - SHは近傍のガウシアンでクラスタリングした代表値をcentroidsに保存し、データを削減

::right::

<img src="/images/sogimg.png" class="w-100 ml-10"/>

---
level: 2
---

# Streamed SOG

<br/>

SOGをベースにしたストリーミング向けフォーマット

空間チャンクによる分割とLoDのどちらも実現

- シーンをBinary Spatial Treeで分割
- 各Leaf NodeがAABBとLODごとのデータ参照を持つ
- LODごとにSOGチャンクを生成
  - 各チャンクは独立したSOGデータセット
  - チャンク内はMorton Orderでソート
- `lod-meta.json` がシーン全体の構造を管理
- Environment Splatで背景Gaussianも管理

---
level: 2
layout: two-cols-header
---

# LCC(.lcc/.lcc2)

::left::

- XGRIDSが仕様策定を進めている
- XGRIDS製のソフトウェアで作成できるが、  
SuperSplatなども扱える
- 空間をOctreeで分割し階層的に管理
- 空間チャンクとLODを扱える
- チャンク内のSplatデータには **既存のフォーマットを利用**
  - SOG / SPZ / PLYに対応
  - LCC2自体は圧縮方式を規定しない
- 空間管理とSplatのエンコード方式を分離した設計

::right::

<div class="flex flex-col items-center justify-center gap-3 h-full ml-8">

  <div class="border-2 border-blue-400 rounded-lg p-3 w-3/4 text-center">
    <div class="font-bold">LCC2</div>
    <div class="text-xs opacity-60">Spatial Tree / LOD</div>
  </div>

  <div class="text-2xl opacity-50">↓</div>

  <div class="grid grid-cols-2 gap-3 w-full">
    <div class="border rounded-lg p-3 text-center">
      <div class="font-bold">Chunk A</div>
      <div class="text-xs opacity-60">LOD 0</div>
    </div>
    <div class="border rounded-lg p-3 text-center">
      <div class="font-bold">Chunk B</div>
      <div class="text-xs opacity-60">LOD 0</div>
    </div>
    <div class="border rounded-lg p-3 text-center">
      <div class="font-bold">Chunk C</div>
      <div class="text-xs opacity-60">LOD 1</div>
    </div>
    <div class="border rounded-lg p-3 text-center">
      <div class="font-bold">Chunk D</div>
      <div class="text-xs opacity-60">LOD 1</div>
    </div>
  </div>

  <div class="text-2xl opacity-50">↓</div>

  <div class="flex gap-3 w-full">
    <div class="border border-green-500 rounded-lg p-3 flex-1 text-center">
      <div class="font-bold">SOG</div>
      <div class="text-xs opacity-60">WebP</div>
    </div>
    <div class="border border-green-500 rounded-lg p-3 flex-1 text-center">
      <div class="font-bold">SPZ</div>
      <div class="text-xs opacity-60">Binary</div>
    </div>
  </div>

  <div class="text-xs opacity-50">概念図：各チャンクは同一形式のSplatデータを参照</div>
</div>

---
level: 2
layout: two-cols-header
---

# glTF(.glb)

::left::

<br/>

- Khronosが中心となって仕様策定している  
3Dモデルフォーマット
- glTFには拡張という形で3D系ベンダーなどが機能を追加できる
- KHR_gaussian_splatting拡張でサポート
- ここでは非圧縮形式だが  
KHR_gaussian_splatting_compression_spz_2が提案中

::right::

<img src="/images/gltf_x.png" class="ml-5" />
