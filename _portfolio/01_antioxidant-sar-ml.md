---
title: "抗酸化物質の構造活性相関研究"
excerpt: "ポリフェノールのチカラをデータで見える化-AIと計算化学で食品の抗酸化能を未来予測を目指しています-<br/>
<img src='../images/portfolio/food_informatics_flowchart.png' width='500' height='300'>"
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
- 文献やデータベース（FoodDBなど）から化合物情報を抽出
- 測定条件の違いによるばらつきの整理

### 2. 構造情報の数値化（Food Informatics）

- 化学構造を記述子に変換（分子記述子、量子化学パラメータ）
- 結合乖離エネルギー(BDE)、HOMO、イオン化ポテンシャル(IP)などを計算
- 構造‐活性の関係を可視化（クラスタリング、化学空間マップ）

### 3. 機械学習による抗酸化能予測モデル

- 小規模データでも機能するアルゴリズム（軽量型のモデル(XGBoostなど), 転移学習など）
- 特徴量選択とSHAP解析による説明可能な予測モデルの構築
- WEBアプリとして公開を目指しています（例：[DPPH予測アプリ](https://dpph-prediction.streamlit.app/)）

### 4. 新規食品成分・高機能化合物の提案

- 食品由来フェノール類の化合物空間を俯瞰
- 予測モデルを活用した有望成分の探索
- 健康機能性食品や医薬品リード化合物の開発支援

<img width="1658" height="1097" alt="image" src="https://github.com/user-attachments/assets/8926a00e-96da-4186-a305-5d30a678d5da" />


## 研究の特徴

### 食品情報学（Food Informatics）の先駆け

食品成分をデータ科学で解析し、予測可能な科学へ

### 分野横断的アプローチ

化学・栄養・情報科学を融合

### 社会実装志向

健康寿命の延伸、食品機能性の科学的裏付け、産業連携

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

## 関連論文

- [Identification of a novel tetrahydroxynaphthalene derivative by chemical screening with ferroptosis inhibitory activity and promising therapeutic potential](https://www.tandfonline.com/doi/abs/10.1080/10715762.2025.2497033)  
  *Free Radical Research*, 2025

- [Kinetic and thermodynamic evaluation of antioxidant reactions: factors influencing the radical scavenging properties of phenolic compounds in foods](https://scijournals.onlinelibrary.wiley.com/doi/10.1002/jsfa.70080)  
  *Journal of the Science of Food and Agriculture*, 2025

- [DPPH Measurements and Structure—Activity Relationship Studies on the Antioxidant Capacity of Phenols](https://www.mdpi.com/2076-3921/13/3/309)  
  *Antioxidants*, 2024, Vol. 13, No. 3, pp. 309

- [Feature Selection for the Interpretation of Antioxidant Mechanisms in Plant Phenolics](https://www.mdpi.com/1420-3049/28/3/1454)  
  *Molecules*, 2023, Vol. 28, No. 3, pp. 1454

- [Hydrophilic Oxygen Radical Absorbance Capacity Values of Low-Molecular-Weight Phenolic Compounds](https://link.springer.com/article/10.1007/s11224-022-01920-4)  
  *Structural Chemistry*, 2022

- [Prediction and Chemical Interpretation of Singlet-Oxygen-Scavenging Activity](https://pubs.rsc.org/en/content/articlehtml/2022/ra/d1ra08918h)  
  *RSC Advances*, 2022

- [Singlet-Oxygen-Scavenging Activity of Small Molecule Compounds by Using Machine Learning](https://www.mdpi.com/2076-3921/10/11/1751)  
  *Antioxidants*, 2021, Vol. 10, No. 11, pp. 1751

## 学会発表(2025年度)

- Takafumi Nishii, Chihiro Tada, Kaname Ichizawa, Takujiro Homma, and Hiroaki Gotoh  
  **Efficient Discovery of Ferroptosis Inhibitors in the Biphenol Space via Synthetic Feasibility Prediction using Positive-Unlabeled Machine Learning**(CBI学会2025年大会)

- 多田知弘, 加藤琉久, 西井崇文, 本間拓二郎, 五東弘昭  
  **量子化学計算・実験化学・細胞実験を統合したフェロトーシス阻害剤の探索**(第15回CSJ化学フェスタ)

- 加藤琉久, 多田知弘, 山内萌衣花, 五東弘昭.  
  **DPPH測定と機械学習を用いたフェノール類の抗酸化能予測**(第15回CSJ化学フェスタ)

## 研究費
- 抗酸化性を示す食品成分の解明と網羅的予測([KAKEN 24K08785](https://kaken.nii.ac.jp/ja/grant/KAKENHI-PROJECT-24K08785/))
- 次世代鉄キレート剤の探索（東レエンジニアリング株式会社「[TRENG Support 2026](https://www.toray-eng.co.jp/news/2026/20261015.html)」）
