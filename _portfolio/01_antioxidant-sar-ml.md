---
title: "抗酸化物質の構造活性相関研究"
excerpt: "ポリフェノールのチカラをデータで見える化-AIと計算化学で食品の抗酸化能を未来予測を目指しています-<br/>
<img src='../images/portfolio/food_informatics_flowchart.png' width='500' height='300'>"
collection: portfolio
published: true
---

## 食品由来化合物の機能を探る食品情報学

**実験 × 計算化学 × 機械学習**

酸化反応は、食品の風味や品質が保存中に低下する原因の一つです。細胞でも、酸化が過度に進むと、細胞膜の脂質が傷つき、細胞の機能が損なわれることがあります。野菜や果物、お茶などには、こうした酸化反応を抑える性質を持つ化合物が含まれています。どの化合物が、どのような条件で酸化を抑えるのかを知ることは、食品の品質を保つ方法を考え、食品由来化合物の働きを理解する手がかりになります。

酸化を抑える性質を**抗酸化能**と呼びます。その評価は、同じ化合物でも、試験の原理や測定条件によって変わります。この違いは、分子のどのような性質を反映しているのでしょうか。我々は、ラジカルとの反応や鉄イオンとの結合に着目し、こうした化学的な性質が、鉄に依存した脂質の酸化を伴う細胞死である**フェロトーシス**への作用とどう関わるのかを調べています。

この問いに取り組むため、実験で化合物の性質を測り、計算化学で構造による働きの違いを考えます。さらに、分子構造と実測データをもとに、未測定の化合物の**抗酸化能を機械学習で予測**し、有望な候補を実験で確かめます。一つの化合物から得た知見を、ほかの化合物の働きの理解や次に調べる候補の選定に活かすことが、我々の進める**食品情報学（Food Informatics）**の目標です。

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
