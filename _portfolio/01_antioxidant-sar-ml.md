---
title: "抗酸化能の解明と活性予測研究"
excerpt: "実験化学と計算化学、機械学習を用いることにより、食品などの抗酸化能について全体像の解明を目指しています-<br/>
<img src='https://github.com/poclab-web/homepage/blob/feature/nagata2/images/portfolio/antioxidant.png' width='500' height='300'>"
collection: portfolio
published: true
---

## 食品由来化合物の機能を探る食品情報学

**実験 × 計算化学 × 機械学習**

私たちのグループでは、化合物の抗酸化機能を分子レベルで理解し、その知見を新たな機能性分子の探索・設計へと展開することを目指しています。生体内の酸化ストレス抑制に重要なラジカル消去能や鉄キレート能などの化学的性質をin vitro試験により定量的に評価し、分子構造と活性の相関を明らかにする研究に取り組んでいます。また、抗酸化機能を多面的に捉えるため、新規評価手法の開発や実験データの蓄積も進めています。
さらに、近年さまざまな病態との関連が示唆されている、脂質過酸化を伴う鉄依存性細胞死「フェロトーシス」に着目し、その阻害剤の探索や分子設計・合成を行っています。
得られた実験結果に対しては、密度汎関数理論（DFT）計算や分子動力学（MD）シミュレーションなどの計算化学的手法を用い、反応機構や分子間相互作用の観点から活性発現の要因を考察しています。また、実験データに基づく機械学習モデリングを通じて、誰もが簡便に利用できる活性予測ツールの開発や、構造活性相関に関する一般性の高い知見の抽出にも取り組んでいます。実験化学・計算化学・データ科学を融合することで、効率的かつ合理的な機能性分子の探索・設計基盤の構築を目指しています。

## 研究の全体像

私たちは、食品に含まれる数千種規模のフェノール類化合物を対象に、以下の統合ワークフローを進めています：

**領域探索 → 測定 → 計算 → 予測 → 活性比較**

### 1. 抗酸化能データの整理と統合

- ORAC法、DPPH法など主要な抗酸化試験で得られたデータを体系化
- 文献やデータベース（FooDBなど）から化合物情報を抽出
- 測定条件の違いによるばらつきの整理
- 新たな測定法の開発

### 2. 構造情報の数値化（Food Informatics）

- 化学構造を記述子に変換（分子記述子、量子化学計算）
- 結合乖離エネルギー(BDE)、HOMO、イオン化ポテンシャル(IP)などを計算
- 構造‐活性の関係を可視化（クラスタリング、化学空間マップ）

### 3. 機械学習による抗酸化能予測モデル

- 小規模データでも機能するアルゴリズムを用いた大規模予測
- 特徴量選択とSHAP解析による説明可能な予測モデルの構築
- WEBアプリとして公開を目指しています（例：[DPPH予測アプリ](https://dpph-prediction.streamlit.app/)）

### 4. 新規食品成分・高機能化合物の提案

- 食品由来フェノール類の化合物空間を俯瞰
- 予測モデルを活用した有望成分の探索
- 食品自体の抗酸化能を予測
- 健康機能性食品や医薬品リード化合物の開発支援

<img width="1658" height="1097" alt="image" src="https://github.com/user-attachments/assets/8926a00e-96da-4186-a305-5d30a678d5da" />

## バイオインフォマティクス的な抗酸化能の評価

近年、**フェロトーシス（鉄依存性細胞死）**という新たな細胞死のメカニズムが注目されており、がん・神経変性疾患・炎症性疾患などとの関連が示唆されています。ポリフェノールの一部には、フェロトーシスを制御する可能性があることも報告されており、抗酸化能とフェロトーシス制御の関係性を探ることは、食品の新たな機能性評価につながると期待されています。



## 研究の特徴

### 食品情報学（Food Informatics）の先駆け

食品成分をデータ科学で解析し、予測可能な科学へ

### 分野横断的アプローチ

化学・栄養・情報科学を融合

### 共同研究



## 将来展望

### 実験で得たデータを計算・機械学習に活かし、その結果を次の実験につなげる

私たちは、この循環を軸に、**化合物の性質や生物活性を理解し、予測する研究**を進めます。実測値と量子化学計算から得られる分子特性を照らし合わせ、活性を左右する要因について仮説を立てます。さらに、機械学習による予測をもとに、次に調べる化合物や測定条件を選びます。そこで得られたデータを再び解析に取り込み、仮説と予測モデルの両方を更新していきます。

### 循環を支えるデータの範囲・量・質

機械学習を活用するうえで重要なのは、**データの範囲・量・質**です。これらの観点から、実験を設計します。

- **範囲** — どのような分子構造や活性をカバーしているか
- **量** — 化合物間の傾向を捉えるのに十分なデータがあるか
- **質** — 測定条件や測定値のばらつきを把握できるか

こうして得られる**信頼性の高い実測データ**を土台に、計算から得られる分子レベルの知見と、機械学習から見えてくる化合物群全体の傾向を結びつけ、分子構造と活性の関係を明らかにしていきます。

### 多様な生物活性の解析と予測へ

これまで取り組んできた抗酸化能や金属キレート能の評価を出発点に、**フェロトーシスの制御や代謝への影響**といった細胞応答にも研究を広げます。化学的な測定値と生物学的な応答を結びつけることで、**食品成分の機能性評価から、目的とする生物活性を持つ化合物の探索・設計まで**、幅広く活用できる研究基盤の構築を目指します。

## 実績

### 関連論文

- [DPPH Measurement for Phenols and Prediction of Antioxidant Activity of Phenolic Compounds in Food](https://doi.org/10.3390/cimb48010012)  
  *Current Issues in Molecular Biology*, 2026, Vol.41, No.1, pp.12

- [Identification of a novel tetrahydroxynaphthalene derivative by chemical screening with ferroptosis inhibitory activity and promising therapeutic potential](https://www.tandfonline.com/doi/abs/10.1080/10715762.2025.2497033)  
  *Free Radical Research*, 2025, Vol.59, Issue.4, pp.321-331

- [Kinetic and thermodynamic evaluation of antioxidant reactions: factors influencing the radical scavenging properties of phenolic compounds in foods](https://scijournals.onlinelibrary.wiley.com/doi/10.1002/jsfa.70080)  
  *Journal of the Science of Food and Agriculture*, 2025, Vol.105, Issue.14, pp.8186-8195

- [DPPH Measurements and Structure—Activity Relationship Studies on the Antioxidant Capacity of Phenols](https://www.mdpi.com/2076-3921/13/3/309)  
  *Antioxidants*, 2024, Vol.13, No.3, pp.309

- [Feature Selection for the Interpretation of Antioxidant Mechanisms in Plant Phenolics](https://www.mdpi.com/1420-3049/28/3/1454)  
  *Molecules*, 2023, Vol.28, No.3, pp.1454

- [Hydrophilic Oxygen Radical Absorbance Capacity Values of Low-Molecular-Weight Phenolic Compounds](https://link.springer.com/article/10.1007/s11224-022-01920-4)  
  *Structural Chemistry*, 2022, Vol.33, pp.1055-1062

- [Prediction and Chemical Interpretation of Singlet-Oxygen-Scavenging Activity](https://pubs.rsc.org/en/content/articlehtml/2022/ra/d1ra08918h)  
  *RSC Advances*, 2022, Vol.12, pp.4094-4100

- [Singlet-Oxygen-Scavenging Activity of Small Molecule Compounds by Using Machine Learning](https://www.mdpi.com/2076-3921/10/11/1751)  
  *Antioxidants*, 2021, Vol.10, No.11, pp.1751

### 学会発表
### 2026年度
- 日本コンピュータ化学会2026春季年会 (発表番号 : 1O05)
- 日本分析化学会第75年会 (発表番号 : Y2004)
- ICPH & ICoFF 2026 (発表番号 : POS-027, POS-099)  
**Student Award : Thermodynamic and Kinetic Evaluation of Iron Chelation under Neutral Conditions: Application to Coffee-Like Mixtures (POS-027)**
- 第16回CSJ化学フェスタ (発表番号 : P3-005, P4-052)  
**優秀ポスター賞 : 中性条件下における鉄キレート特性の熱力学的・速度論的評価法の開発と応用 (P3-005)**
- CBI学会2026年大会 (発表番号 : P02-10, P06-08)
- 分析イノベーション交流会 (発表番号 : UP-08)
- 第17回スクリーニング学研究会 (発表番号 : A47)
- 日本コンピュータ化学会2026秋季年会 (発表番号 : 2P7, 2P10, 2P18)
  ** ポスター賞 : 計算化学を活用した探究型分子設計学習教材MOLAの開発と教育実践 **
- 第19回日本ポリフェノール学会 (発表番号 : P-14, P-15)  
**最優秀若手ポスター賞 : ポリフェノールの新規物性評価法：Fe2+捕捉能とキレート安定性の二軸評価 (P-15)**

<details  markdown="1">
  <summary>昨年度以前</summary>

#### 2025年度
- 第15回CSJ化学フェスタ (発表番号 : P2-61, P2-63)
- CBI学会2025年大会 (発表番号 : P02-08)

</details>

## 研究費
- 抗酸化性を示す食品成分の解明と網羅的予測([KAKEN 24K08785](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-24K08785/))
- 次世代鉄キレート剤の探索（東レエンジニアリング株式会社「[TRENG Support 2026](https://www.toray-eng.co.jp/news/2026/20261015.html)」）
