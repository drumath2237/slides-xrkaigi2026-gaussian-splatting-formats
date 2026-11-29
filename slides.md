---
# You can also start simply with 'default'
theme: default
title: 多種多様な3DGSデータフォーマットを整理して理解しよう
info: |
  XR Kaigi 2026での登壇資料
  https://xrkaigi.com/session/3dgs-data-formats/
author: にー兄さん@drumath2237
class: text-left
# https://sli.dev/custom/highlighters.html
highlighter: shiki
# https://sli.dev/guide/drawing
drawings:
  persist: false
# enable MDC Syntax: https://sli.dev/guide/syntax#mdc-syntax
mdc: true
fonts:
  sans: M PLUS 2
  mono: JetBrains Mono
layout: intro
hideInToc: true
download: true
export:
  dark: true
colorSchema: dark
exportFilename: xrkaigi2026-gaussian-splatting-formats
transition: none
seoMeta:
  ogImage: auto
comark: true
---

<style>
.intro h1{
    font-size: 3.2rem;
    line-height: 1;
}
</style>

# 多種多様な
# 3DGS[データフォーマット]{style="color:#33CCFF"}を
# 整理して理解しよう

### にー兄さん[@ninisan_drumath](https://twitter.com/ninisan_drumath)
### XR Kaigi 2026

---
layout: two-cols
hideInToc: true
---

<style>
.slidev-layout {
    font-size: 1.1rem
}
</style>

## にー兄さん

ソフトウェアエンジニア@HoloLab inc.

- Microsoft MVP for Developer Technologies
- 『現実世界を拡張するWebXRプログラミング』  
SoftwareDesign誌にて連載中
- Babylon.js勉強会 / Iwaken Lab. / 3DGS Meetup

<br/>

### 好きな技術

Babylon.js / WebXR Device API /  
Android XR / 3D Gaussian Splatting

- <bi-twitter /> [@ninisan_drumath](https://x.com/ninisan_drumath)
- <bi-github /> [@drumath2237](https:github.com/drumath2237)
- <bi-bluesky /> [@drumath2237.bsky.social](https://bsky.app/profile/drumath2237.bsky.social)

::right::

<img src="https://pbs.twimg.com/profile_images/1113849253548269568/4uy_K_LA_400x400.png" class="rounded-lg h-65 ml-20"/>
<img src="/images/realavatar.jpg" class="rounded-lg h-45 ml-65 mt--10"/>

---
hidenToc: true
layout: section
---

## 本日の資料は撮影・SNS共有OKです📸

<br/>

## （公開予定）

---
level: 2
---

# 本日のお話

<br/>

PLY, SPZ, LCC,...  
3DGSのフォーマットって（実は）たくさんありますよね

<v-click>

どんな特徴を持っているか知っていますか？

</v-click>


<v-click>

最適なフォーマットの選択はできていますか？
</v-click>

<v-click>

## → 本日は”フォーマット”について深堀っていきます

※スキャンとかモデル作成についての話ではなく  
　3DGSを利用する観点でのお話になります

</v-click>


---
level: 2
---

# 本日のゴール

<br/>

- 3DGSのデータについて詳しくなる
- 3DGSファイルフォーマットの最適な選択ができるようになる

<br>

# ターゲット / 要求知識

<br>

- 普段3DGSを扱っているエンジニアやPM
- 3D Gaussian Splattingの基礎知識がある
- 大学数学・コンピュータサイエンスの基礎知識があるとより良いです

---
level: 2
---

# アジェンダ

<Toc :maxDepth="1"/>

---
src: ./pages/part1.md
---

---
src: ./pages/part2.md
---

---
src: ./pages/part3.md
---

---
src: ./pages/part4.md
---

---
layout: center
---

# おわりに

---
level: 2
---

# まとめ

---
level: 2
---

# 参考文献
