---
title: "Tada Chihiro"
collection: members
layout: single
author_profile: false
permalink: /members/tada-chihiro/
---

<style>
  .tada-profile {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 1.25rem 2rem;
    padding: clamp(1.1rem, 4vw, 2rem);
    margin: 1rem 0 2rem;
    background: linear-gradient(135deg, #edf5ff, #f7faff);
    border: 1px solid #d5e4f5;
    border-left: 5px solid #2463a6;
    border-radius: 12px;
    color: #24364b;
  }

  .tada-profile__text {
    flex: 1 1 250px;
    min-width: 0;
  }

  .tada-profile .tada-profile__name {
    margin: 0;
    padding: 0;
    border: 0;
    color: #163b62;
    font-size: clamp(1.7rem, 4vw, 2.2rem);
    line-height: 1.2;
  }

  .tada-profile p {
    margin: 0 0 0.75rem;
  }

  .tada-profile .tada-profile__roman {
    margin: 0.3rem 0 0.85rem;
    color: #4c627b;
  }

  .tada-profile__intro {
    color: #163b62;
    font-weight: 600;
  }

  .tada-profile__photo {
    display: block;
    width: 150px;
    max-width: 100%;
    height: auto;
    border-radius: 9px;
    box-shadow: 0 3px 12px #163b6226;
  }

  .tada-profile__links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
  }

  .tada-profile__link {
    display: inline-block;
    padding: 0.35rem 0.75rem;
    border: 1px solid #b5cce5;
    border-radius: 6px;
    background: #fff;
    color: #174f86;
    font-size: 0.9rem;
  }

  .page__content:has(.tada-profile) > h2 {
    margin-top: 2rem;
    padding-bottom: 0.4rem;
    border-bottom: 2px solid #d5e4f5;
    color: #163b62;
  }

  .page__content:has(.tada-profile) th {
    background: #eaf2fc;
    color: #163b62;
  }

  .tada-presentations {
    margin: 1rem 0;
    padding: 0.65rem 0.9rem;
    border: 1px solid #d5e4f5;
    border-radius: 8px;
  }

  .tada-presentations > summary {
    padding: 0.4rem 0.6rem;
    border-radius: 5px;
    background: #eaf2fc;
    color: #174f86;
    cursor: pointer;
  }
</style>

<div class="tada-profile">
  <div class="tada-profile__text">
    <h2 class="tada-profile__name">多田 知弘</h2>
    <p class="tada-profile__roman" lang="en">Chihiro Tada</p>
    <p>
      横浜国立大学大学院 理工学府 化学・生命系理工学専攻<br>
      博士課程前期2年・五東研究室
    </p>
    <p class="tada-profile__intro">
      分子の性質を測る分析手法を開発し、実験・計算化学・機械学習を組み合わせて、分子構造と性質の関係を理解・予測する研究をしています。
    </p>
    <nav class="tada-profile__links" aria-label="外部プロフィール">
      <a class="tada-profile__link" href="https://scholar.google.co.jp/citations?hl=ja&amp;user=u-XfXNMAAAAJ">Google Scholar</a>
      <a class="tada-profile__link" href="https://note.com/yokokoku_2025">note</a>
      <a class="tada-profile__link" href="https://x.com/yokokoku_2025">X</a>
      <a class="tada-profile__link" href="https://www.instagram.com/chihiro.tada_chem/">Instagram</a>
    </nav>
  </div>
  <img class="tada-profile__photo"
       src="{{ '/assets/images/members/tada/profile.webp' | relative_url }}"
       alt=""
       width="150">
</div>

## 研究

### 実験・計算・機械学習で分子の性質を理解する

<figure style="max-width: 760px; margin: 1rem auto 1.5rem;">
  <img src="{{ '/assets/images/members/tada/research-approach.png' | relative_url }}"
       alt="実験・計算化学・機械学習を双方向の矢印で結び、それぞれの長所と課題を示した図"
       style="display: block; width: 100%; height: auto;">
</figure>

私の研究では、**化学的に意味のある性質を定義し、それを測る分析手法を開発する**ことを大切にしています。これまで、知りたい現象に合わせて測定系を設計し、化合物間の違いを比較できる指標をつくってきました。こうして得た実測値は、分子構造との関係を調べる基準となり、未測定の化合物の性質を予測する際の**目的変数（予測対象）**にもなります。

たとえば、食品由来化合物の鉄キレート研究では、**鉄を初期にどれだけ捕捉するか**と、**形成した錯体が配位子交換に対してどれだけ安定か**を分けて評価する測定法を開発しました。現在は、得られた実測値を量子化学計算から求めた錯体の構造や電子状態と照らし合わせ、分子構造の違いがどちらの挙動に関わるのかを調べています。

目指しているのは、**実験・計算化学・機械学習の結果を、互いに次の判断に生かす研究**です。計算から得た仮説を実験で確かめ、機械学習による候補の比較や既存データの分布をもとに、次に測る化合物や追加で計算する分子を選びます。予測と実測に差があれば、その差を手がかりに、測定条件や分子構造についての仮説、予測に用いる分子の特徴を見直します。

### 研究の原点

函館工業高等専門学校では、有機合成化学の研究室に所属し、自分で反応を仕込んで分子を合成していました。狙った生成物が得られるのは面白かった一方で、「なぜこの反応が起きるのか」「分子の構造が少し変わると、なぜ結果も変わるのか」と疑問に思うことがよくありました。実験で見えた違いを、分子の構造や電子状態から説明できたら面白い。そう思うようになったのが、今の研究の原点です。

横浜国立大学への編入後に出会ったのが、ケモインフォマティクス(化学情報学)です。分子の構造を数値で表し、複数の化合物の実験結果と照らし合わせることで、どんな分子の特徴が結果の違いに関わっているのかを探れることに惹かれました。高専の研究室で感じていた疑問を、データから掘り下げる方法に出会ったことが、今の研究につながっています。

横浜国立大学への編入後、函館工業高等専門学校の『学校案内 2024』に卒業生として寄稿しました。高専で培った有機合成やプログラミングの基礎が、当時の大学での研究にどうつながっていたかを紹介しています。  
[学校案内 2024「先輩からのメッセージ」（冊子14ページ・PDF）](https://www.hakodate-ct.ac.jp/wp-content/uploads/2024/05/gakkoannai2024.pdf#page=8)

## 経歴

| 年月 | 所属・経歴 |
| --- | --- |
| 2022年3月 | 函館工業高等専門学校 物質環境工学科 卒業 |
| 2023年4月 | 横浜国立大学 理工学部 化学・生命系学科 化学EPに3年次編入 |
| 2025年4月 | 横浜国立大学大学院 理工学府 化学・生命系理工学専攻 博士課程前期 入学 |
| 2027年4月 | 横浜国立大学大学院 博士課程後期へ進学予定 |

## 受賞歴

| 年 | 学会・大会 | 賞名 | 横浜国立大学の記事 |
| --- | --- | --- | --- |
| 2026 | 第19回日本ポリフェノール学会学術集会 | **[最優秀若手ポスター発表賞](https://sites.google.com/view/polyphenol19/%E3%83%9B%E3%83%BC%E3%83%A0)** | [受賞記事・写真](https://www.ynu.ac.jp/hus/engk/025532/detail.html) |
| 2026 | 日本コンピュータ化学会2026年秋季年会 | **[優秀ポスター賞](https://sites.google.com/view/2026au/%E3%83%9B%E3%83%BC%E3%83%A0)** | [受賞記事・写真](https://www.ynu.ac.jp/hus/engk/025479/detail.html) |
| 2026 | 第16回CSJ化学フェスタ | **[優秀ポスター発表賞](https://festa.csj.jp/2026/document/award.pdf#page=2)** | 近日公開 |
| 2026 | ICPH & ICoFF 2026 | **[Student Presentation Award（ポスター発表）](https://smartconf.jp/content/icph-icoff2026/award_winners)** | [受賞記事・写真](https://www.ynu.ac.jp/hus/engk/023727/detail.html) |

## 研究助成

- **東レエンジニアリング TRENG Support**（2026年採択）  
  研究課題「次世代鉄キレート剤の探索」  
  [横浜国立大学の採択記事](https://www.ynu.ac.jp/hus/engk/024676/detail.html) · [東レエンジニアリングの採択発表](https://www.toray-eng.co.jp/news/2026/20261015.html)

## 学術論文

- **[Competition-Derived Relative Reactivity and 3D Electronic-State Analysis of Site- and Facial Selectivity in NaBH₄/MeOH Ketone Reductions](https://pubs.acs.org/jaaucr/article/6/9/5465/5429621/Competition-Derived-Relative-Reactivity-and-3D)**  
  Daimon Sakaguchi, Taisei Kawasaki, Mayu Itakura, **Chihiro Tada**, Hiroaki Gotoh  
  *JACS Au*, **6**(9), 5465–5477 (2026).

- **[DPPH Measurement for Phenols and Prediction of Antioxidant Activity of Phenolic Compounds in Food](https://doi.org/10.3390/cimb48010012)**  
  Riku Kato, **Chihiro Tada**, Moeka Yamauchi, Yuto Matsumoto, Hiroaki Gotoh  
  *Current Issues in Molecular Biology*, **48**(1), 12 (2026).

- **[Kinetic and thermodynamic evaluation of antioxidant reactions: factors influencing the radical scavenging properties of phenolic compounds in foods](https://doi.org/10.1002/jsfa.70080)**  
  Moeka Yamauchi, Yukino Kitamura, **Chihiro Tada**, Riku Kato, Hiroaki Gotoh  
  *Journal of the Science of Food and Agriculture*, **105**(14), 8186–8195 (2025).

- **[Identification of a novel tetrahydroxynaphthalene derivative by chemical screening with ferroptosis inhibitory activity and promising therapeutic potential](https://doi.org/10.1080/10715762.2025.2497033)**  
  Takujiro Homma, **Chihiro Tada**, Moeka Yamauchi, Yuto Matsumoto, Shinji Matsunaga, Shuji Akai, Hiroaki Gotoh, Shuhei Tomita  
  *Free Radical Research*, **59**(4), 321–331 (2025).

## 国内学術専門誌への寄稿

- **機械学習による食品由来フェノールの抗酸化能予測 ― 食品情報学が拓く予防医療の可能性 ―**  
  加藤 琉久、**多田 知弘**、五東 弘昭  
  『Precision Medicine』第9巻第11号（2026年10月号）

- **機械学習による植物フェノールの抗酸化能予測**  
  加藤 琉久、**多田 知弘**、五東 弘昭  
  『細胞』第58巻第9号（2026年8月号）

- **植物由来フェノールの抗酸化能を機械学習で評価する食品情報学**  
  加藤 琉久、**多田 知弘**、五東 弘昭  
  『アグリバイオ』第10巻第3号（2026年3月号）

## 教育・学外活動

- **探究型分子設計学習教材 MOLA の開発と教育実践**（2026年）  
  学生が目標の吸収波長に近づくように分子構造を考え、量子化学計算の結果をもとに設計を見直す学部実験を設計・実施しました。2026年度は学部3年生73名が参加しました。

- **[Science Castle World 2026](https://castle.lne.st/schedule/scw2026/)**（2026年12月）  
  日本語ポスター発表 審査員

- **第2回 ケモインフォマティクス×ハッカソン合宿 in 横浜**  
  主催として企画・運営を担当しました。

- **第1回 ケモインフォマティクス×ハッカソン合宿 in 横浜**  
  主催として企画・運営を担当し、横浜国立大学・東京大学・お茶の水女子大学との連携を調整しました。  
  [開催案内](https://zenn.dev/poclab_techblog/articles/32394ed5a4fd68) · [開催報告](https://zenn.dev/poclab_techblog/articles/3e6a35c3da3d72)

## 学会発表

○は発表者を示します。

### 本人発表

#### 2026年

- **ポリフェノールの新規物性評価法：Fe²⁺捕捉能とキレート安定性の二軸評価**  
  ○**多田 知弘**、向井 裕哉、加藤 琉久、五東 弘昭  
  第19回日本ポリフェノール学会学術集会（12月5日、P-15）  
  **最優秀若手ポスター発表賞**

- **計算化学を活用した探究型分子設計学習教材MOLAの開発と教育実践**  
  ○**多田 知弘**、渡邉 翔琉、板倉 茉由、藤野 智子、松本 真哉、五東 弘昭  
  日本コンピュータ化学会2026年秋季年会（11月28日、2P07）  
  **ポスター賞**

- **中性条件下における鉄キレート特性の熱力学的・速度論的評価法の開発と応用**  
  ○**多田 知弘**、向井 裕哉、加藤 琉久、五東 弘昭  
  分析イノベーション交流会（11月5日、UP-08）

- **中性条件下における鉄キレート特性の熱力学的・速度論的評価法の開発と応用**  
  ○**多田 知弘**、向井 裕哉、加藤 琉久、五東 弘昭  
  第16回CSJ化学フェスタ（10月20日、P3-005）  
  **優秀ポスター発表賞**

- **Thermodynamic and Kinetic Evaluation of Iron Chelation under Neutral Conditions: Application to Coffee-Like Mixtures**  
  ○**Chihiro Tada**, Hiroya Mukai, Riku Kato, Hiroaki Gotoh  
  ICPH & ICoFF 2026（10月14日、POS-027）  
  **Student Presentation Award（ポスター発表）**

- **中性条件下における鉄キレート能の熱力学的・速度論的評価**  
  ○**多田 知弘**、向井 裕哉、加藤 琉久、五東 弘昭  
  日本分析化学会第75年会（9月16日、Y2004）

#### 2025年

- **量子化学計算・実験化学・細胞実験を統合したフェロトーシス阻害剤の探索**  
  ○**多田 知弘**、加藤 琉久、西井 崇文、本間 拓二郎、五東 弘昭  
  第15回CSJ化学フェスタ（10月22日、P2-063）

<details class="tada-presentations" markdown="1">
<summary><strong>共同発表（14件）</strong></summary>

#### 2026年

- **機械学習を用いたフェノール類の抗酸化能予測による食品の抗酸化能評価**  
  ○加藤 琉久、**多田 知弘**、五東 弘昭  
  第19回日本ポリフェノール学会学術集会（12月5日、P-14）

- **機械学習を用いたin vitro抗酸化能予測による食品の抗酸化主要成分の推定**  
  ○加藤 琉久、**多田 知弘**、五東 弘昭  
  スクリーニング学研究会（11月26日、A47）

- **競争反応の実験データと立体電子状態インフォマティクスを用いたケトン還元の位置・面選択性予測**  
  ○坂口 大門、川崎 太勢、板倉 茉由、**多田 知弘**、五東 弘昭  
  第49回ケモインフォマティクス討論会（11月11日、2O08）

- **Direct C–C Dimerization of Phenolic Compounds as a Molecular Design Strategy for Ferroptosis Inhibitors**  
  ○Takafumi Nishii, **Chihiro Tada**, Kaname Ichizawa, Hiroya Mukai, Riku Kato, Takujiro Homma, Hiroaki Gotoh  
  CBI学会2026年大会（10月27–28日、P06-08）

- **Machine Learning Prediction of in vitro Antioxidant Activity in Food-Related Compounds and Their Mixtures Using Standardized Experimental Data**  
  ○Riku Kato, **Chihiro Tada**, Hiroaki Gotoh  
  CBI学会2026年大会（10月27–28日、P02-10）

- **フェノール類化合物のフェロトーシス阻害活性に関する統合的評価**  
  ○向井 裕哉、西井 崇文、**多田 知弘**、加藤 琉久、一澤 要守、本間 拓二郎、五東 弘昭  
  第16回CSJ化学フェスタ（10月21日、P4-052）

- **反応速度のデータ化と立体電子状態インフォマティクスによるケトン還元の位置・面選択性予測**  
  ○坂口 大門、川崎 太勢、板倉 茉由、**多田 知弘**、五東 弘昭  
  第16回CSJ化学フェスタ（10月20日、P1-001）  
  **優秀ポスター発表賞（共同発表演題）**

- **Machine learning prediction of antioxidant capacity of food components and estimation of key contributors**  
  ○Riku Kato, **Chihiro Tada**, Hiroaki Gotoh  
  ICPH & ICoFF（10月15日、POS-099）

- **反応速度のデータ化と立体電子状態インフォマティクスによるケトン還元の位置・面選択性予測**  
  ○坂口 大門、川崎 太勢、板倉 茉由、**多田 知弘**、五東 弘昭  
  基礎有機化学討論会（9月11日）

- **機械学習を用いた抗酸化能の定量予測による食品の抗酸化能評価と抗酸化主成分の推定**  
  ○加藤 琉久、**多田 知弘**、五東 弘昭  
  日本コンピュータ化学会2026年春季年会（6月4日、1O05）

#### 2025年

- **Efficient Discovery of Ferroptosis Inhibitors in the Biphenol Space via Synthetic Feasibility Prediction using Positive-Unlabeled Machine Learning**  
  ○Takafumi Nishii, **Chihiro Tada**, Kaname Ichizawa, Takujiro Homma, Hiroaki Gotoh  
  CBI学会2025年大会（10月28–29日、P2-08）

- **競争反応の実験データを活用したケトンの還元選択性の予測**  
  ○板倉 茉由、坂口 大門、川崎 太勢、**多田 知弘**、五東 弘昭  
  第15回CSJ化学フェスタ（10月23日、P5-007）  
  **優秀ポスター発表賞（発表者：板倉 茉由）** · [横浜国立大学の受賞記事・共著者との写真](https://www.ynu.ac.jp/hus/engk2/34505/detail.html)

- **DPPH測定と機械学習を用いたフェノール類の抗酸化能予測**  
  ○加藤 琉久、**多田 知弘**、山内 萌衣花、五東 弘昭  
  第15回CSJ化学フェスタ（10月22日、P2-061）

#### 2024年

- **競争反応を用いたケトンの還元選択性の網羅的な定量実験法の開発**  
  ○川崎 太勢、坂口 大門、**多田 知弘**、伴 尚哉、五東 弘昭  
  第14回CSJ化学フェスタ（10月24日、P9-009）

</details>
