---
title: "機械学習×計算化学による機能性材料探索"
excerpt: "計算化学(DFT, MD)と機械学習の融合による新規機能性材料の設計・予測・最適化<br/>
<img src='../images/portfolio/02/GA_AWPC.png' width='500' height='300'>"
collection: portfolio
published: true
---

<!--
ここのページに使用する画像は、他の班と混じらないよう
homepage/images/02/
の中に格納してます。
-->

<!--
ここのページに使用している.scssクラスは
homepage/_scss/private/_02.scss
を参照してます。色とか諸々変えたい時はそこを変更してね。
-->

## プロジェクト概要
<!--200〜300時程度-->
近年、従来の研究者の経験則に依存する試行錯誤的なアプローチに代わる、理論計算と機械学習を組み合わせた予測的アプローチが材料科学の分野において注目が集まっています。本プロジェクトでは、従来の計算化学的手法と機械学習的手法を融合した新たなマテリアルインフォマティクス的な材料探索手法を開発し、新規機能性材料の効率的な探索・設計を目指しています。

<!--以下は研究のキーワードをまとめている箇所。キーワードのところ以外触れないこと！-->
<div class="keyword-box">
<strong>キーワード</strong>: マテリアルズインフォマティクス / 光重合開始剤 / 機能性高分子 / 機械学習 / 転移学習 / ベイズ最適化 / DFT計算 / 励起状態計算 / MD計算
</div>

## メンバー
<!--学年順-->
- Takahata Fuka (M2)
- Watanabe Kakeru (M1)
- Yoshioka Tatsuki (B4)

## **研究内容・研究成果**

<!--
以下は研究内容を更新する際のテンプレート。コピペで増やしてください。全角括弧（）で括られている内容以外変更しないこと！

コピペここから下-----------------------
<details markdown="1" class="publication-details">
<summary>（研究テーマ名）</summary>
（研究内容。150字程度）

![]({{ site.baseurl }}//images/portfolio/02/（グラフィカルアブストラクトの画像名）.png)

### 扱っている手法
（手法１） / （手法２） / （必要に応じて手法nまで増やしてください）

</details>
コピペここから上-----------------------
-->

<details markdown="1" class="publication-details">
<summary>新規光重合開始剤開発</summary>

機械学習および計算化学を用いて、物性値予測および高性能化合物の選考を効率的に行うことを目的としている。また、さらにファインチューニングや転移学習を利用して、実験データ取得に必要な合成・測定時間の短縮を図り、オキシムエステルをはじめとした光重合開始剤において新規化合物の探索を目指す。 

![]({{ site.baseurl }}//images/portfolio/02/GA_Takahata_202612.png)

### 扱っている手法
DFT計算 / 機械学習 

</details>

<details markdown="1" class="publication-details">
<summary>ベイズ最適化を用いた光機能性分子の効率的探索</summary>

光機能性分子の光吸収特性は、置換基の種類や位置といったわずかな構造変化によって大きく変化する。そのため、多数の候補分子を効率的に評価することが重要である。量子化学計算によって光吸収特性を予測できるが、計算コストが高く、すべての候補分子を評価することは難しい。本研究では、機械学習によって計算すべき分子を逐次選定するベイズ最適化を用い、効率的な分子探索を行っている。特に、分子の特徴をどのように数値化し、機械学習に取り入れるかという点に注力している。 

![]({{ site.baseurl }}//images/portfolio/02/GA_Watanabe_202612.png)

### 扱っている手法
励起状態計算 / ベイズ最適化 

</details>

<details markdown="1" class="publication-details">
<summary>機械学習を用いたMDシミュレーションの解析と高分子物性予測手法の開発</summary>

分子動力学(MD)シミュレーションの時間履歴から原子移動度や局所構造変化、分子運動の変化などを特徴量として抽出し、機械学習モデルによって各種物性を予測する。さらに、SHAP解析を用いて各特徴量の寄与を解析し、高分子の動的構造と物性の関係性を解き明かすことを目的とする。

![]({{ site.baseurl }}//images/portfolio/02/GA_Yoshioka_202612.png)

### 扱っている手法
MD計算 / DFT計算 / ガウス過程回帰モデル / SHAP解析

</details>

## 研究成果
- フェニル1,4-ジヒドロキシ-2-ナフトエート（DHNA-Ph）が最適な光増感剤であることを発見
- LED光源（405nm）使用時の重合促進効果を確認
- 電子移動メカニズムによる光増感機構を解明

## 今後の展開
<!--今の所全テーマの内容を集約していますが、今後どうするかは不明-->
- 機械学習を用いたMD計算における時間履歴の解釈：時間履歴に新たな解釈性を与え、機械学習を用いた新たな物性予測手法の開発に活用。
- 探索手法の普及：現在までに得られて知見を生かした、探索手法のアプリケーション化による普及を目指す。
- 合成結果との比較による性能検証：予測により提案された分子を実際の合成し、予測の性能検証を目指す。

## 学会発表
- 渡邉翔琉、髙畑風花、長野遥、檜森俊一、山田暁彦、五東弘昭, 量子化学計算及び機械学習を用いた新規光重合開始剤の探索, 第15回CSJ化学フェスタ (P3-005)
- 渡邉 翔琉、五東 弘昭, 光機能性分子創出のための自動ベイズ最適化フレームワーク, 第16回CSJ化学フェスタ (P9-005)
- 高畑 風花、渡辺 裕也、宇都口 真彦、長野 遥、山田 暁彦、五東 弘昭,機械学習および量子化学計算を用いた新規光重合開始剤の探索, 第16回CSJ化学フェスタ (P9-010)

<details markdown="1" class="publication-details">
<summary>過去の学会発表</summary>

<!--卒業生の学会発表はここに追加していく。古いものが上、新しいものが下です。チームメンバーでもAWPC関係ないものは載せなくてOK-->

- 高橋 拓志、檜森 俊一、池尻 雄治郎、五東 弘昭, 新規重合禁止分子の設計に向けた1,4-ナフトキノンの重合禁止機構の解析, 第8回CSJ化学フェスタ (P7-055)
- 瀬戸遼太郎、佐藤有理紗、井内啓太、檜森俊一、五東弘昭, アントラセン誘導体の光分解機構の解明, 第8回CSJ化学フェスタ (P7-054)
- 瀬戸遼太郎、佐藤有理紗、井内啓太、檜森俊一、五東弘昭, 近紫外LEDライトによるアントラセン誘導体の光分解反応機構解明, 第9回CSJ化学フェスタ (P7-045)
- 李 殷碩、瀬戸遼太郎、井内啓太、檜森俊一、五東弘昭, 置換ナフタレン・アントラセン誘導体の増感機構の解明, 第9回CSJ化学フェスタ (P8-019)
- 瀬戸遼太郎、佐藤有理紗、井内啓太、檜森俊一、五東弘昭, 9,10-ジアルコキシアントラセンの光分解機構解明と反応制御, 第10回CSJ化学フェスタ (P3-022)
- 杉山 朋輝、五東 弘昭、寺尾 郁珠、緒方 裕子、檜森 俊一、岡部 明弘, ジオキシアントラセン及びジオキシナフタレンの光ラジカル硬化加速機構の解明, 第11回CSJ化学フェスタ (P6-030)
- 李 殷碩、小林 有希、関澤 拓也、檜森 俊一、山田 暁彦、五東 弘昭, 新規開始剤であるシリルオキシアントラキノンの光重合機構の解明,第13回CSJ化学フェスタ (P5-001)
- 渡辺 裕也、宇都口 真彦、関澤 拓也、檜森 俊一、山田 暁彦、五東 弘昭, 量子化学計算及び機械学習を用いた新規光重合開始剤であるオキシムエステルの設計及び開発, 第14回CSJ化学フェスタ (P9-015)

</details>

## 関連論文
<!--チームメンバーが第一著者で出した論文をまとめてます。-->
- [Naphthoic Acid Derivatives as Photosensitizers for Short-wavelength α-Hydroxyacetophenone Photoinitiators](https://www.jstage.jst.go.jp/article/photopolymer/37/1/37_135/_article/-char/ja/)
  *Journal of Photopolymer Science and Technology*, 2024, Vol. 37, No. 1, pp. 135-140
- [Mechanism for the photodegradation of 9,10-dibutoxyanthracene in the presence of air](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0263526)
  *PLoS ONE*, 2022, 17(3): e0263526
- [Polymerization inhibition mechanism of 1, 4-naphthoquinone by experimentation and DFT calculations](https://www.nature.com/articles/s41428-019-0206-3)
  *Polymer Journal*, 2020, 52, 499–507
- [関連研究論文 (Nature Polymer Journal)](https://www.nature.com/articles/s41428-019-0206-3)
  *Polymer Journal*, Nature Publishing Group

## 関連特許
<!--チームが関わった特許内容をまとめています。-->
- US12065521B2[Compound having polycyclic aromatic skeleton, and endoperoxide compound of same](https://patents.google.com/patent/US12065521B2/en)
