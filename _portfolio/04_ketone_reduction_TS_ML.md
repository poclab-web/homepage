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
  --surface: #ffffff;
  --shadow: 0 10px 28px rgba(0, 0, 0, 0.14);
}
html[data-theme="dark"] .ketone-project {
  --accent: #8de1eb;
  --tint: #263e43;
  --outline: #63898e;
  --surface: #2e3436;
  --shadow: 0 10px 28px rgba(0, 0, 0, 0.45);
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
.ketone-project .term-tip {
  appearance: none;
  background: none;
  border: 0;
  padding: 0 .1em;
  margin: 0;
  font: inherit;
  color: var(--accent);
  border-bottom: 1.5px dotted var(--accent);
  cursor: help;
  display: inline;
  text-align: left;
  line-height: inherit;
  border-radius: 3px;
  transition: background-color .15s ease;
}
.ketone-project .term-tip:hover,
.ketone-project .term-tip:focus-visible,
.ketone-project .term-tip[aria-expanded="true"] {
  background: var(--tint);
  outline-offset: 2px;
}
.ketone-project .keywords .kw-chip {
  padding: .2em .75em;
  background: var(--tint);
  color: inherit;
  border: 1px solid transparent;
  border-radius: 1em;
  cursor: pointer;
}
.ketone-project .keywords .kw-chip::after {
  content: "ⓘ";
  margin-left: .3em;
  color: var(--accent);
  font-size: .9em;
}
.ketone-project .keywords .kw-chip:hover,
.ketone-project .keywords .kw-chip:focus-visible,
.ketone-project .keywords .kw-chip[aria-expanded="true"] {
  border-color: var(--accent);
}
.ketone-project .keywords .kw-hint {
  padding: .2em 0;
  background: none;
  opacity: .7;
}
.ketone-project .term-popover {
  position: fixed;
  z-index: 1000;
  width: min(380px, calc(100vw - 24px));
  max-height: 60vh;
  overflow-y: auto;
  padding: .95em 1.1em;
  background: var(--surface);
  color: inherit;
  border: 1px solid var(--outline);
  border-top: 3px solid var(--accent);
  border-radius: 8px;
  box-shadow: var(--shadow);
  font-size: .88rem;
  line-height: 1.65;
}
.ketone-project .term-popover[hidden],
.ketone-project .term-backdrop[hidden] {
  display: none;
}
.ketone-project .term-popover-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: .75em;
  margin-bottom: .45em;
}
.ketone-project .term-popover-head strong {
  color: var(--accent);
  font-size: .95em;
}
.ketone-project .term-popover-close {
  background: none;
  border: 0;
  color: inherit;
  opacity: .7;
  cursor: pointer;
  font-size: 1.25em;
  line-height: 1;
  padding: 0 .2em;
}
.ketone-project .term-popover-close:hover,
.ketone-project .term-popover-close:focus-visible {
  opacity: 1;
}
.ketone-project .term-popover-body {
  margin: 0;
  white-space: pre-line;
}
.ketone-project .term-backdrop {
  display: none;
}
@media (max-width: 760px), (hover: none) {
  .ketone-project .term-backdrop:not([hidden]) {
    display: block;
    position: fixed;
    inset: 0;
    z-index: 999;
    background: rgba(0, 0, 0, .42);
  }
}
@media (max-width: 760px) {
  .ketone-project .term-popover {
    top: auto !important;
    left: 0 !important;
    right: 0;
    bottom: 0;
    width: 100%;
    max-height: 70vh;
    border-radius: 14px 14px 0 0;
    border-left: 0;
    border-right: 0;
    border-bottom: 0;
    padding: 1.1em 1.25em calc(1.25em + env(safe-area-inset-bottom));
  }
}
</style>

<div class="ketone-project" markdown="1">
<div class="members" role="group" aria-label="メンバー">
  <a href="{{ site.baseurl }}/members/sakaguchi-daimon/">坂口 大門</a>
  <a href="{{ site.baseurl }}/members/ichizawa-kaname/">一澤 要守</a>
  <span>板倉 茉由</span><span>尾石 智紀</span><span>西 晃介</span>
</div>
<div class="keywords" role="group" aria-label="キーワード">
  <button type="button" class="term-tip kw-chip" data-term="kw-dft" aria-expanded="false">DFT計算</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-electronic" aria-expanded="false">電子状態</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-ts" aria-expanded="false">遷移状態解析</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-selectivity" aria-expanded="false">反応選択性</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-nucleophilic" aria-expanded="false">求核反応</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-asym" aria-expanded="false">不斉還元</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-site" aria-expanded="false">位置選択性</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-facial" aria-expanded="false">面選択性</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-ml" aria-expanded="false">機械学習</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-qssr" aria-expanded="false">QSSR</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-fine" aria-expanded="false">ファインケミカル</button>
  <button type="button" class="term-tip kw-chip" data-term="kw-green" aria-expanded="false">グリーンケミストリー</button>
  <span class="kw-hint">ⓘ タップ／ホバーで解説</span>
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

<h2 id="本研究の社会的意義">本研究の社会的意義</h2>

有機合成化学では、分子の「どこ（位置）」に「どちら側（面）」から反応させ、「右手型・左手型（不斉）」をどう作り分けるかが極めて重要です。たとえば、<button type="button" class="term-tip" data-term="cyclic" aria-expanded="false">環状ケトンの反応</button>では置換基を1つ変えただけで反応する面が逆転したり、反応点を2つ持つ<button type="button" class="term-tip" data-term="diketone" aria-expanded="false">ジケトン</button>では位置と面の選択性が複雑に絡み合ったりするため、これまでは熟練者の「経験と勘」による膨大な試行錯誤に頼らざるを得ませんでした。

本研究では、面選択性・不斉選択性およびジケトンの位置面選択性を対象に、分子構造と選択性の関係を数式で解き明かす <button type="button" class="term-tip" data-term="qssr" aria-expanded="false">QSSR（定量的立体選択性相関）</button> を推進しています。反応を支配する法則を定量的に可視化することで、以下の価値を生み出します。

- **<button type="button" class="term-tip" data-term="pharma" aria-expanded="false">医薬品開発・ファインケミカルの推進</button>：** 立体構造の違いが薬効や安全性、香りを左右する医薬品・香料などの分野で、狙った異性体だけをピンポイントに合成する設計指針を提供し、開発スピードを高めます。
- **<button type="button" class="term-tip" data-term="green" aria-expanded="false">省資源化とグリーンケミストリー</button>：** 経験頼みの実験から「戦略的な反応設計」へ転換することで、無駄な試行錯誤や副生成物（廃棄物）を削減し、環境負荷の低い持続可能なものづくりに貢献します。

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

---

<div class="term-backdrop" id="ketone-term-backdrop" hidden></div>
<div class="term-popover" id="ketone-term-popover" role="dialog" aria-modal="false" aria-labelledby="ketone-term-title" hidden>
  <div class="term-popover-head">
    <strong id="ketone-term-title"></strong>
    <button type="button" class="term-popover-close" aria-label="閉じる">×</button>
  </div>
  <p class="term-popover-body" id="ketone-term-body"></p>
</div>
</div>

<script>
(() => {
  const TERMS = {
    cyclic: {
      title: 'なぜ定量的な解析が必要か（環状ケトン）',
      body: 'たとえば、環状ケトン（シクロヘキサノン誘導体など）の還元や付加反応では、反応点から離れた位置の置換基を「かさ高い基」や「電子求引基」に1つ変えるだけで、試薬が分子の表側と裏側のどちらから反応するか（面選択性）が大きく変わり、優先する立体構造が逆転する場合があります。'
    },
    diketone: {
      title: '複数の反応点を持つジケトンの難しさ',
      body: '反応点を2つ持つジケトンでは、「2つのカルボニル基のどちらが優先して反応するか（位置選択性）」と「表裏のどちらから反応するか（面選択性）」が同時に影響し合います。分子の形（立体障害）と電気の偏り（電子的効果）が複合的に作用するため、「かさ高いからこちら側が塞がるはずだ」といった定性的な直感だけでは結果を予測しきれないケースが少なくありません。'
    },
    qssr: {
      title: 'QSSR（定量的立体選択性相関）による戦略的設計',
      body: 'QSSRによって分子構造と選択性の関係を数式で表し、構造因子を数値化して「どの要因がどの程度、選択性に寄与しているか」を定量的に把握・体系化することで、初めて経験則に依存しない戦略的な反応設計が可能になります。合成化学における試行錯誤のコストを下げ、効率的で環境負荷の低い分子設計・製造プロセスの確立を目指しています。'
    },
    pharma: {
      title: '医薬品・香料における立体構造と工程削減',
      body: '医薬品、農薬、香料などのファインケミカル分野では、分子のわずかな立体構造の違いが機能や安全性を大きく左右します（たとえば香料分子のカルボンは、右手型と左手型でスペアミントとキャラウェイという異なる香りとして知覚され、医薬品でも片方のみが薬効を示しもう片方が効果を持たない、あるいは副作用を引き起こす例があります）。\nまた、近年の創薬ターゲットの多くは複数の官能基を含む複雑な構造を持つため、性質の似た反応点から狙った1か所・1方向だけを選択的に変換できれば、保護・脱保護といった余分な工程を省き、新薬候補化合物の合成や探索を大幅に効率化できます。'
    },
    green: {
      title: '省資源化とグリーンケミストリー',
      body: '従来の試行錯誤型のアプローチでは、目的の立体異性体を得るために多数の反応条件を検証する必要があり、多量の試薬・有機溶媒・エネルギーが消費されてきました。また、選択性が低い反応では目的外の異性体が副生成物（廃棄物）として生じ、その分離・精製にも多くのコストと環境負荷がかかります。\nQSSRを用いて実験前に高い選択性を示す基質や反応条件を絞り込めれば、不要な実験回数と廃棄物の発生を根本から削減でき、省資源化と環境負荷の低減を両立するグリーンケミストリーに直接貢献できます。'
    },
    'kw-dft': {
      title: 'DFT計算',
      body: '密度汎関数理論（Density Functional Theory）に基づく量子化学計算です。電子の密度から分子のエネルギーや安定な構造、電子の分布を求められ、実験だけでは見えない分子の性質を調べるのに使います。'
    },
    'kw-electronic': {
      title: '電子状態',
      body: '分子の中で電子がどのように分布し、どのエネルギー準位（分子軌道）を占めているかという状態です。反応のしやすさや、試薬が分子のどこを攻撃しやすいかを左右します。'
    },
    'kw-ts': {
      title: '遷移状態解析',
      body: '反応の途中で最もエネルギーが高くなる瞬間の構造（遷移状態）を計算で求め、その構造やエネルギーを比較する解析です。どの生成物ができやすいかを分子レベルで説明できます。'
    },
    'kw-selectivity': {
      title: '反応選択性',
      body: '複数の生成物ができうる反応で、特定の生成物がどれだけ優先してできるかを表す性質です。位置選択性・面選択性・不斉選択性（エナンチオ選択性）などがあります。'
    },
    'kw-nucleophilic': {
      title: '求核反応',
      body: '電子が豊富な試薬（求核剤）が、電子の不足した原子を攻撃して新しい結合をつくる反応です。ケトンの炭素原子へのヒドリド（H⁻）や有機金属試薬の付加が代表例です。'
    },
    'kw-asym': {
      title: '不斉還元',
      body: 'ケトンなどを還元するときに、鏡像関係にある2つの生成物（右手型・左手型）のうち一方を優先してつくる反応です。医薬品などの合成で重要な手法です。'
    },
    'kw-site': {
      title: '位置選択性',
      body: '分子内に反応できる場所が複数あるとき、どの位置で優先して反応が起こるかという性質です。2つのカルボニル基を持つジケトンでは、どちらが先に還元されるかが問題になります。'
    },
    'kw-facial': {
      title: '面選択性',
      body: '平面的な反応部位（カルボニル基など）に対して、試薬が表側と裏側のどちらから近づいて反応するかという性質です。反応する面によって生成物の立体構造が変わります。'
    },
    'kw-ml': {
      title: '機械学習',
      body: 'データから規則性をコンピュータに学習させ、未知の対象を予測する手法です。本研究では、分子の立体構造や電子状態の情報から反応選択性を予測し、その決定要因を解釈するために用いています。'
    },
    'kw-qssr': {
      title: 'QSSR（定量的立体選択性相関）',
      body: 'Quantitative Structure–Selectivity Relationship の略です。分子構造の特徴を数値化し、反応選択性との関係を数式やモデルで表すことで、選択性の予測や決定要因の解明に役立てます。'
    },
    'kw-fine': {
      title: 'ファインケミカル',
      body: '医薬品・農薬・香料・電子材料など、高い純度や特定の機能が求められ、少量・多品種で製造される高付加価値な化学製品です。わずかな構造の違いが機能を左右するため、精密な合成技術が求められます。'
    },
    'kw-green': {
      title: 'グリーンケミストリー',
      body: '有害な物質や廃棄物の発生を設計段階から減らし、資源やエネルギーを効率よく使うことをめざす化学の考え方です。「持続可能な化学」とも呼ばれます。'
    }
  };

  const popover = document.getElementById('ketone-term-popover');
  const backdrop = document.getElementById('ketone-term-backdrop');
  const titleEl = document.getElementById('ketone-term-title');
  const bodyEl = document.getElementById('ketone-term-body');
  const closeBtn = popover?.querySelector('.term-popover-close');
  const triggers = Array.from(document.querySelectorAll('.ketone-project .term-tip'));
  if (!popover || !backdrop || !titleEl || !bodyEl || !triggers.length) return;

  const canHover = window.matchMedia('(hover: hover) and (pointer: fine)');
  const isNarrow = window.matchMedia('(max-width: 760px)');
  let activeBtn = null;
  let pinned = false;
  let closeTimer = null;

  const clearTimer = () => {
    if (closeTimer) {
      clearTimeout(closeTimer);
      closeTimer = null;
    }
  };

  const positionPopover = (btn) => {
    if (isNarrow.matches) {
      popover.style.top = '';
      popover.style.left = '';
      return;
    }
    const pad = 12;
    const gap = 8;
    const rect = btn.getBoundingClientRect();
    const popRect = popover.getBoundingClientRect();
    let left = rect.left;
    if (left + popRect.width > window.innerWidth - pad) {
      left = window.innerWidth - popRect.width - pad;
    }
    left = Math.max(pad, left);

    let top = rect.bottom + gap;
    if (top + popRect.height > window.innerHeight - pad && rect.top - gap - popRect.height >= pad) {
      top = rect.top - popRect.height - gap;
    } else if (top + popRect.height > window.innerHeight - pad) {
      top = Math.max(pad, window.innerHeight - popRect.height - pad);
    }
    popover.style.left = `${left}px`;
    popover.style.top = `${top}px`;
  };

  const closeTip = () => {
    clearTimer();
    popover.hidden = true;
    backdrop.hidden = true;
    if (activeBtn) {
      activeBtn.setAttribute('aria-expanded', 'false');
      activeBtn = null;
    }
    pinned = false;
  };

  const openTip = (btn, lock = false) => {
    const data = TERMS[btn.dataset.term];
    if (!data) return;
    clearTimer();
    if (activeBtn && activeBtn !== btn) {
      activeBtn.setAttribute('aria-expanded', 'false');
    }
    activeBtn = btn;
    pinned = lock;
    titleEl.textContent = data.title;
    bodyEl.textContent = data.body;
    btn.setAttribute('aria-expanded', 'true');
    popover.hidden = false;
    backdrop.hidden = !(isNarrow.matches || !canHover.matches);
    positionPopover(btn);
  };

  const scheduleClose = () => {
    if (pinned || !canHover.matches || isNarrow.matches) return;
    clearTimer();
    closeTimer = setTimeout(closeTip, 140);
  };

  triggers.forEach((btn) => {
    btn.addEventListener('mouseenter', () => {
      if (canHover.matches && !isNarrow.matches && !pinned) {
        openTip(btn, false);
      }
    });
    btn.addEventListener('mouseleave', scheduleClose);
    btn.addEventListener('click', (e) => {
      e.stopPropagation();
      if (activeBtn === btn && pinned && !popover.hidden) {
        closeTip();
      } else {
        openTip(btn, true);
      }
    });
  });

  popover.addEventListener('mouseenter', clearTimer);
  popover.addEventListener('mouseleave', scheduleClose);
  closeBtn?.addEventListener('click', closeTip);
  backdrop.addEventListener('click', closeTip);

  document.addEventListener('click', (e) => {
    if (!popover.hidden && !popover.contains(e.target) && !e.target.closest('.term-tip')) {
      closeTip();
    }
  });
  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && !popover.hidden) closeTip();
  });
  window.addEventListener('resize', () => {
    if (!popover.hidden && activeBtn) {
      backdrop.hidden = !(isNarrow.matches || !canHover.matches);
      positionPopover(activeBtn);
    }
  });
})();
</script>

