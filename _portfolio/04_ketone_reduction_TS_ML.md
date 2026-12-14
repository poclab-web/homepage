---
title: "反応選択性の解析と予測"
description: "実験・計算化学・機械学習を組み合わせ、反応の選択性予測と決定要因の解析をしています。​"
excerpt: "実験・計算化学・機械学習を組み合わせ、反応の選択性予測と決定要因の解析をしています。​<br/>
<img src='../images/portfolio/QSSR_image.png' width='500' height='300'>"
collection: portfolio
published: true
---

<style>
.ketone-project {
  --accent: #0b7285;
  --tint: #f0f9fa;
  --outline: #b8dadd;
}
html[data-theme="dark"] .ketone-project {
  --accent: #8de1eb;
  --tint: #263e43;
  --outline: #63898e;
}
.ketone-project h2 {
  scroll-margin-top: 6rem;
  margin: 1.5em 0 .75em;
  padding: .45em .75em;
  border: 0;
  border-left: 4px solid var(--accent);
  border-radius: 0 6px 6px 0;
  background: var(--tint);
}
.ketone-project h3 { scroll-margin-top: 6rem; }
.ketone-project .members, .ketone-project .keywords {
  display: flex;
  flex-wrap: wrap;
  gap: .4em 1em;
  margin-bottom: .8em;
}
.ketone-project .keywords { gap: .45em; font-size: .8em; }
.ketone-project .keywords span {
  padding: .2em .75em;
  background: var(--tint);
  border-radius: 1em;
}
.ketone-project .topics {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: .75rem;
}
.ketone-project .topics a {
  display: flex;
  flex-direction: column;
  gap: .6em;
  padding: 1em;
  border: 1px solid var(--outline);
  border-radius: 8px;
  color: inherit;
  text-decoration: none;
  font-size: .9em;
}
.ketone-project .topics strong, .ketone-project .topics small {
  color: var(--accent);
}
.ketone-project .topics small { margin-top: auto; }
.ketone-project .topics a:hover, .ketone-project .topics a:focus-visible {
  border-color: var(--accent);
  background: var(--tint);
}
@media (max-width: 760px) {
  .ketone-project .topics { grid-template-columns: 1fr; }
}
</style>

<div class="ketone-project" markdown="1">
<div class="members" role="group" aria-label="メンバー">
  <a href="{{ site.baseurl }}/members/sakaguchi-daimon/">坂口 大門</a>
  <a href="{{ site.baseurl }}/members/ichizawa-kaname/">一澤 要守</a>
  <span>板倉 茉由</span><span>尾石 智紀</span><span>西 晃介</span>
</div>
<div class="keywords" role="group" aria-label="キーワード">
  <span>DFT計算</span><span>電子状態</span><span>遷移状態解析</span><span>反応選択性</span>
  <span>求核反応</span><span>不斉還元</span><span>位置選択性</span><span>機械学習</span>
</div>

<h2 id="研究目的">研究目的</h2>

私たちは、こうした分子の構造と性質の関係を、**化学と情報科学**の両面から解き明かす研究グループです。化学実験や計算化学から得られる情報を活用し、新しい分子や材料の発見・設計を目指しています。

<h2 id="研究テーマ一覧">研究テーマ一覧</h2>

<nav class="topics" aria-label="研究テーマの目次">
  <a href="#theme-1">
    <strong>01　面選択性</strong>
    <span>環状ケトンの求核反応では、どちらの面から反応する？</span>
    <small>詳しく見る →</small>
  </a>
  <a href="#theme-2">
    <strong>02　不斉選択性</strong>
    <span>ケトンの不斉還元では、R体とS体のどちらができやすい？</span>
    <small>詳しく見る →</small>
  </a>
  <a href="#theme-3">
    <strong>03　位置・面選択性</strong>
    <span>ジケトンのどの位置が、どちらの面から還元される？</span>
    <small>詳しく見る →</small>
  </a>
</nav>

<h2 id="研究の背景">研究の背景</h2>

有機合成化学では、分子の電子状態や立体構造のわずかな違いで、反応の進みやすさや生成物の構造が変化します。そのため、目的とする化合物を効率よく合成するには、反応性を制御することが重要です。

これまでも、実験や計算化学、機械学習を用いて反応の仕組みを解析する研究が進められてきました。しかし、多様な反応に対し、反応性の決定要因を説明することは容易ではありません。

そこで我々のグループでは、機械学習に適したデータを収集する実験手法の確立から、量子化学計算で得られる分子の立体的な電子状態を活用した機械学習モデルの構築を通して、分子構造と反応性の関係性を定量的に解明することに取り組んでいます。

実験・量子化学計算・機械学習による統合的な解析を通じて、効率的な反応設計や新たな化学反応の開発を目指しています。

![実験と計算を組み合わせたケトン反応選択性研究の概要](../../images/portfolio/QSSR_abstruct.png)

<h2 id="研究テーマ">研究テーマ</h2>

### 1. 環状ケトンの求核反応の面選択性
{: #theme-1}

環状ケトンのどちらの面で反応が起こりやすいかを予測し、その違いを分子の立体・電子状態から説明しました。狙った立体構造を得るための反応設計につながる研究です。

[原著論文 — *Journal of Chemical Information and Modeling*（2024）](https://doi.org/10.1021/acs.jcim.4c00101)

### 2. ケトンの不斉還元におけるエナンチオ選択性
{: #theme-2}

ケトンの不斉還元で、どちらの鏡像異性体が優先して生じるかを左右する要因を調べました。目的の立体配置を持つアルコールを得るための触媒選びに役立つ知見です。

[原著論文 — *The Journal of Physical Chemistry A*（2025）](https://doi.org/10.1021/acs.jpca.5c03510)

### 3. ケトン還元の位置・面選択性
{: #theme-3}

複数の反応部位を持つジケトンについて、どのケトン基が、どちらの面から優先して還元されるかを予測しました。分子内の狙った位置と立体配置を選び分けるための指針につながります。

[原著論文 — *JACS Au*（2026）](https://doi.org/10.1021/jacsau.6c01269)

<h2 id="学会発表受賞">学会発表・受賞</h2>

<details markdown="1">
<summary>2026年度（発表8件）</summary>

- 2026年11月11日: 坂口 大門, 川崎 太勢, 板倉 茉由, 多田 知弘, 五東 弘昭. 「競争反応の実験データと立体電子状態インフォマティクスを用いたケトン還元の位置・面選択性予測」. [第49回ケモインフォマティクス討論会](https://sites.google.com/view/chemoinfo2026/プログラム), 奈良県コンベンションセンター, 2O08.
- 2026年10月22日: 板倉 茉由, 川崎 太勢, 尾石 智紀, 坂口 大門, 五東 弘昭. 「データ駆動型解析によるケトン還元反応に内在する物理有機化学的原理の抽出」. [第16回CSJ化学フェスタ2026](https://festa.csj.jp/2026/program/index.html), タワーホール船堀, P8-005. 板倉 茉由さんが**優秀ポスター発表賞**を受賞.
- 2026年10月20日: 坂口 大門, 川崎 太勢, 板倉 茉由, 多田 知弘, 五東 弘昭. 「反応速度のデータ化と立体電子状態インフォマティクスによるケトン還元の位置・面選択性予測」. [第16回CSJ化学フェスタ2026](https://festa.csj.jp/2026/program/index.html), タワーホール船堀, P1-001. 坂口 大門さんが**優秀ポスター発表賞**を受賞.
- 2026年10月20日: 一澤 要守, 西井 崇文, 下野 真輝, 坂口 大門, 五東 弘昭. 「立体・電子状態に基づくケトン不斉還元反応の比較」. [第16回CSJ化学フェスタ2026](https://festa.csj.jp/2026/program/index.html), タワーホール船堀, P1-043.
- 2026年9月11日: 坂口 大門, 川崎 太勢, 板倉 茉由, 多田 知弘, 五東 弘昭. 「反応速度のデータ化と立体電子状態インフォマティクスによるケトン還元の位置・面選択性予測」. [第36回基礎有機化学討論会](https://chem.s.kanazawa-u.ac.jp/coord/event/poc36/), 金沢市文化ホール.
- 2026年6月4日: 坂口 大門, 下野 真輝, 五東 弘昭. 「遷移状態の非共有結合相互作用場のデータ駆動解析による反応選択性の予測と解釈」. [日本コンピュータ化学会2026年春季年会](https://www.sccj.net/events/nenkai/2026sp/program.html), 東京科学大学, 1P05. 坂口 大門さんが[**優秀ポスター賞**を受賞](https://www.sccj.net/aboutus/award/).
- 2026年6月4日: 板倉 茉由, 川崎 太勢, 尾石 智紀, 坂口 大門, 五東 弘昭. 「データ駆動解析によるケトン還元反応に内在する物理有機化学的原理の抽出」. [日本コンピュータ化学会2026年春季年会](https://www.sccj.net/events/nenkai/2026sp/program.html), 東京科学大学, 1O06.
- 2026年5月16日: 板倉 茉由, 川崎 太勢, 尾石 智紀, 坂口 大門, 五東 弘昭. 「データ駆動型解析によるケトン還元反応に内在する物理有機化学的原理の抽出」. 第90回有機合成化学協会関東支部シンポジウム（横浜シンポジウム）, 慶應義塾大学矢上キャンパス, C26.

</details>

<details markdown="1">
<summary>2025年度（発表4件）</summary>

- 2026年2月18日: D. Sakaguchi, M. Shimono, H. Gotoh. Fusion of transition state analysis and data-driven approach for stereoselectivity prediction in asymmetric ketone reduction. [Gaussian Workshop](https://www.hulinks.co.jp/2025/12/16/gaussian-workshop/), 東京科学大学.
- 2025年12月: D. Sakaguchi, M. Shimono, H. Gotoh. Fusion of transition state analysis and data-driven approach for stereoselectivity prediction in asymmetric ketone reduction. Pacifichem, Hawaii.
- 2025年11月19日: D. Sakaguchi, M. Shimono, H. Gotoh. Analysis of Asymmetric Reduction of Ketones Using Three-Dimensional Electronic States. 第9回ケモインフォマティクス秋の学校, 奈良春日野国際フォーラム, P-8.
- 2025年10月: 板倉 茉由さんが [第15回CSJ化学フェスタ2025で「優秀ポスター発表賞」を受賞](https://www.ynu.ac.jp/hus/engk2/34505/detail.html). 受賞発表タイトル: 「競争反応の実験データを活用したケトンの還元選択性の予測」.

</details>

<details markdown="1">
<summary>2024年度（発表4件）</summary>

- 2024年12月: 坂口 大門さんが [第47回ケモインフォマティクス討論会で優秀講演賞を受賞](https://www.ynu.ac.jp/hus/engk2/32847/detail.html).
- 2024年12月18日: 坂口 大門, 下野 真輝, 五東 弘昭. 「電子状態を評価する分子場解析法を用いたケトンの不斉還元反応のエナンチオ選択性の予測と解釈」. [第47回ケモインフォマティクス討論会](https://sites.google.com/view/chemoinfo2024/%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0?authuser=0), 金沢商工会議所, O19.
- 2024年10月24日: 川崎 太勢, 坂口 大門, 多田 知弘, 伴 尚哉, 五東 弘昭. 「競争反応を用いたケトンの還元選択性の網羅的な定量実験法の開発」. 第14回CSJ化学フェスタ, タワーホール船堀, P9-009.
- 2024年10月22日: 下野 真輝, 坂口 大門, 五東 弘昭. 「分子場解析法によるケトンの不斉水素化反応の面選択性の予測と解釈」. 第14回CSJ化学フェスタ, タワーホール船堀, P1-016.
- 2024.10.20: 坂口 大門, 五東 弘昭. 立体電子状態を評価する機械学習モデルによるケトンの求核反応の面選択性の予測と解釈. [日本コンピュータ化学会2024年秋季年会](https://touche-np.org/sccj), 室蘭, 1O07.
- 2024年9月12日: 坂口 大門, 五東 弘昭. 「立体電子状態を評価する機械学習モデルによるケトンの求核反応の面選択性の予測と解釈」. 第34回基礎有機化学討論会, 札幌コンベンションセンター, 2A02.
- 2024年9月12日: 下野 真輝, 坂口 大門, 五東 弘昭. 「分子場解析法によるケトンの不斉水素化反応の面選択性の予測と解釈」. 第34回基礎有機化学討論会, 札幌コンベンションセンター, 2P149.

</details>

<details markdown="1">
<summary>2023年度（発表3件）</summary>

- 2023年11月30日: D. Sakaguchi, H. Gotoh. Explanation and prediction of nucleophilic reaction’s facial selectivity of cyclic ketones by calculating steric and orbital factor. 第8回ケモインフォマティクス秋の学校, 奈良春日野国際フォーラム, P-6.
- 2023年10月18日: 坂口 大門, 下野 真輝, 五東 弘昭（発表者: 下野 真輝）. 「分子場解析法を用いた立体因子の定量と可視化によるケトンの還元面選択性の予測と解釈」. CSJ化学フェスタ, タワーホール船堀, P5-002.
- 2023年10月17日: 坂口 大門, 五東 弘昭. 「剛体球原子モデルを用いた立体因子の定量によるケトンの還元面選択性の予測と解釈」. CSJ化学フェスタ, タワーホール船堀, P1-002.

</details>

<details markdown="1">
<summary>2022年度（発表2件）</summary>

- 2022年11月18日: 坂口 大門, 五東 弘昭. 「三次元モデルによる立体障害の定量化・ケトンの還元選択性の予測と反応機構の解明」. 第45回ケモインフォマティクス討論会, 九州大学筑紫キャンパス, 1A-06.
- 2022年10月18日: 坂口 大門, 五東 弘昭. 「幾何学計算による立体障害の定量化・ケトンの還元選択性の予測と反応機構の解明」. CSJ化学フェスタ, タワーホール船堀, P2-003.

</details>

<details markdown="1">
<summary>2021年度（発表1件）</summary>

- 2021年10月19日: 坂口 大門, 五東 弘昭. 「立体障害の定量化によるケトンの還元の立体選択性の予測」. CSJ化学フェスタ, オンライン, P1-006.

</details>

<h2 id="関連論文">関連論文</h2>
- [**Sakaguchi**, D.](https://scholar.google.com/citations?user=vYnG95MAAAAJ&hl=en&oi=sra); Kawasaki, T.; Itakura, M.; [Tada, C.](https://scholar.google.com/citations?user=u-XfXNMAAAAJ&hl=en&oi=sra); [Gotoh, H.](https://scholar.google.com/citations?user=R-J5YZsAAAAJ&hl=en&oi=sra). "[Competition-Derived Relative Reactivity and 3D Electronic-State Analysis of Site- and Facial Selectivity in NaBH₄/MeOH Ketone Reductions](https://doi.org/10.1021/jacsau.6c01269)." *JACS Au* 6.9 (2026), 5465–5477.
- Sakaguchi, D.; Shimono, M.; Gotoh, H. "[Analysis of Asymmetric Reduction of Ketones Using Three-Dimensional Electronic States.](https://doi.org/10.1021/acs.jpca.5c03510)" The Journal of Physical Chemistry A 129.39 (2025): 8945-8958.
- 坂口 大門, 五東 弘昭. "[立体電子状態の定量評価による求核反応の面選択性の起源の解明.](https://doi.org/10.2477/jccj.2024-0043)" Journal of Computer Chemistry, Japan 24.1 (2025): A18-A24.
- Sakaguchi, D.; Gotoh, H. "[Using Three-Dimensional Information to Predict and Interpret the Facial Selectivities of Nucleophilic Additions to Cyclic Ketones.](https://doi.org/10.1021/acs.jcim.4c00101)" Journal of Chemical Information and Modeling 64.8 (2024): 3213-3221.
- Sakaguchi, D.; Gotoh, H. "[Quantification of Steric Hindrance by Geometric Calculation, Prediction of the Reductive Selectivity of Ketones, and Clarification of Reaction Mechanism.](https://doi.org/10.21203/rs.3.rs-1715167/v1)" (2022).

<h2 id="関連リンク">関連リンク</h2>
- [横浜国立大学プレスリリース: 分子の電子状態の解析による化学反応選択性の予測モデルの開発](https://www.ynu.ac.jp/hus/koho/31704/detail.html)
- [ケムステ: 機械学習と計算化学を融合したデータ駆動的な反応選択性の解明](https://www.chem-station.com/blog/2024/04/nack.html)

<h2 id="用語集">用語集</h2>
**<span id="ts-structure">1. TS構造</span>**：
分子は反応するとき、結合の長さや結合角を変化させながら反応します。その過程では分子のエネルギーが一度上昇し、生成物へ向かう途中で極大値をとります。このエネルギー極大点に対応する瞬間の構造を TS 構造といいます。

**<span id="facial-selectivity">2. 面選択性</span>**：
炭素などが環状につながり、その環にケトン基が結合している分子を還元した場合、ヒドロキシ基が環に対して上側に結合する場合と下側に結合する場合の 2 パターンが生じます。このようにアルコールの立体がさまざまな要因から決定される現象を面選択性といいます。

**<span id="salem-klopman">3. Salem-Klopman 式</span>**：
求核剤と基質の相互作用を、軌道相互作用や静電相互作用などの観点から整理して反応性を議論するための考え方です。どの部位が反応しやすいか、どの方向から反応が進みやすいかを理解する際の基礎になります。

**<span id="electron-density">4. 電子密度</span>**：
分子内の各位置にどれだけ電子が存在しやすいかを表す量です。反応しやすい部位や相互作用の起こりやすさを議論する際の基礎になります。

**<span id="esp">5. 静電ポテンシャル</span>**：
分子のまわりの電荷分布に由来するポテンシャルで、分子がほかの分子とどのような静電的相互作用を示すかを可視化・定量化するのに用いられます。

**<span id="comfa">6. CoMFA</span>**：
Comparative Molecular Field Analysis の略称です。分子の周囲に広がる立体場や静電場を三次元グリッド上で表現し、構造と活性・選択性の関係を解析する手法です。

**<span id="dft">7. DFT</span>**：
Density Functional Theory（密度汎関数理論）の略称です。電子密度を基本量として分子の電子状態を求める量子化学計算手法で、反応経路や遷移状態の解析によく用いられます。

**<span id="nci">8. NCI plot</span>**：
Non-Covalent Interaction plot の略称です。電子密度とその勾配を用いて、分子内外で働く弱い相互作用を可視化する手法です。

**<span id="sapt">9. SAPT</span>**：
Symmetry-Adapted Perturbation Theory の略称です。分子間相互作用エネルギーを静電相互作用、分散力、交換反発などの成分に分けて解析する理論です。

**<span id="regioselectivity">10. 位置選択性</span>**：
ケトン基が複数ある分子では、それぞれのケトン基の周辺環境によって還元されやすさが異なります。このようにどのケトン基が還元されるかが決まる現象を位置選択性といいます。

**11. 量子化学計算**：
原子や分子の電子状態をシュレーディンガー方程式をもとに数値的に求める方法です。原子は原子核と電子から構成され、その特性は主に電子の状態によって決まります。電子は非常に小さいため、運動方程式 mα = F のような古典力学では運動を記述できませんが、量子力学の基本方程式であるシュレーディンガー方程式を近似することで数値的な表現が可能になります。([参考リンク](https://www.jstage.jst.go.jp/article/oubutsu/86/8/86_720/_pdf/-char/en))

**12. 構造最適化**：
分子の最も安定な、すなわち最も存在確率の高い立体構造を求めることです。

**13. 機械学習**：
入力したデータのパターンや規則性をコンピュータが学習することです。定期テスト対策のために過去問を解き、テストの傾向をつかもうとすることに近いイメージです。

**14. モデル**：
正しい予測結果を得るために、データをどのように判断するかを仕組み化したものです。学習した結果をもとに作成されます。過去問を解いたあと、教科書のどのあたりを重点的に勉強すれば点数が取れそうか、逆にどこには勉強時間を割くべきでないか、といった指針を立てるイメージです。

</div>
