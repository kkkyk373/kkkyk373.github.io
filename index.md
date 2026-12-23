---
layout: profile
title: 林 秀樹 · Hideki Hayashi
---

<header class="hero" markdown="1">
<div class="masthead" markdown="1">
<div markdown="1">

# 林 秀樹 · Hideki Hayashi

奈良先端科学技術大学院大学（NAIST）数理情報学研究室 博士後期課程

</div>
<nav aria-label="リンク" markdown="1">

- [English](en.md)
- [研究ノート](qstmf.md)
- [GitHub](https://github.com/kkkyk373)
- [LinkedIn](https://www.linkedin.com/in/hideki-hayashi-8696702b6/)

</nav>
</div>

<span>自転車が</span><span>一台もないとき、</span><br><span>何人が</span><span>借りに来たのか。</span>
{: .lead}

シェアサイクルの貸出履歴には、借りられずに帰った人の記録が残りません。私は、こうしたデータの欠け方を手がかりに、都市の移動需要を推定する研究をしています。関心があるのは、車両をどこに何台置くかという判断に、推定結果をどう役立てるかです。
{: .intro}

{% include stockout-figure.html
c_name="地点 C" c_times="貸出 8:01、8:03、8:05" c_note="残り55分の利用希望者が記録に現れません。"
d_name="地点 D" d_times="貸出 8:20、8:42、8:59" d_note="同じことが起きるのは最後の1分です。"
key_stock="残っている自転車（3台から）" key_rental="貸出" key_unobserved="在庫切れで需要を観測できなかった時間"
caption="朝8時から9時まで、途中の返却や補充がない例です。時刻と台数は説明用の架空のデータです。"
%}

</header>
<main markdown="1">
<section class="section" markdown="1">

## 代表研究

<div class="columns columns-featured" markdown="1">
<div class="study" markdown="1">

### 貸出時刻から見えない需要を推定する

**[2026年度 人工知能学会 全国大会優秀賞](https://www.ai-gakkai.or.jp/about/award/jsai_award-conf/)（ポスターセッション発表部門）**
{: .award}

朝の1時間で、用意した3台がすべて貸し出されたとします。最後の1台が出たのは、開始から5分後か、終了間際か。同じ「3台」という記録でも、途中の返却や補充がなければ、在庫切れで需要を観測できなかった時間は大きく異なります。

この違いを利用する手法 **QSTMF** を提案しました。生存時間解析で各車両が貸し出されるまでの時間を扱い、最初から在庫がない地点・時間帯は、他の地点と共有する需要パターンから補います。

[研究ノートを読む](qstmf.md)　·　[論文を読む](https://doi.org/10.11517/pjsai.JSAI2026.0_1YinB17)
{: .links}

</div>
<div class="result" markdown="1">

{% include mae-bars.html baseline="貸出件数を使う比較手法" %}

30地点・148時間枠のシミュレーションで、需要強度の再構成における平均絶対誤差（MAE）は、貸出件数を使う比較手法の **1.783** に対し、QSTMFでは **0.974** でした。

</div>
</div>
</section>
<section class="section" markdown="1">

## モビリティ需要予測と移動パターンの分析

<div class="columns" markdown="1">
<article class="study" markdown="1">

![](assets/img/region-transfer.svg)

### ある都市の移動データを、別の都市の予測に使えるか

移動履歴の少ない地域で、どの地域のデータを学習に使うとよいかを調べています。地域内の地点どうしの関係をグラフで表し、最適輸送を使って地域間の構造の類似度を測ります。通勤の出発地・目的地間の移動量を対象に、学習元の選び方と予測誤差の関係を検討しました。

[最適輸送によるグラフ転移を用いたモビリティ需要予測](https://jglobal.jst.go.jp/detail?JGLOBAL_ID=202602217326348288)  
林 秀樹、梶 洋隆、池田 和司 · 第38回自律分散システム・シンポジウム · 2026年2月
{: .source}

</article>
<article class="study" markdown="1">

![](assets/img/origin-destination.svg)

### 移動の出発地と目的地は、時間帯でどう変わるか

ニューヨークのシェアサイクル Citi Bike の利用履歴を分析しました。文章の話題を推定するために使われる潜在的ディリクレ配分法（LDA）を拡張し、出発時刻・出発地・目的地をまとめてモデル化しました。平日の早朝に駅周辺で多く見られる移動や、週末の昼過ぎに公園やフェリー乗り場に集中する移動などを抽出しました。

[拡張LDAモデルによる動的起終点分布推定](https://doi.org/10.11517/pjsai.JSAI2025.0_1F3OS40a02)  
林 秀樹、梶 洋隆、池田 和司 · 第39回人工知能学会全国大会 · 2025年5月
{: .source}

</article>
</div>
</section>
<section class="experience" markdown="1">

## 研究・開発経験

モビリティデータ分析
: 京都大学の研究プロジェクトでリサーチアシスタントとして、大規模な交通・移動データの生成、処理、分析を担当しました（2023年5月〜2026年3月）。

自然言語処理
: 企業の長期インターンで、実験資料やスライドから技術報告書を生成する試作システムの開発に参加しました。Pythonで情報抽出から大規模言語モデルによる文章生成までの処理を実装しました。

研究支援
: 2026年4月、奈良先端科学技術大学院大学の博士学生向けフェローシップ [NAIST Granite Program](https://naist-granite.jp/) に採択されました。

研究では主に Python を使い、PyTorch・NumPy で統計モデルを実装しています。予測手法の比較には scikit-learn、移動履歴や地理データの処理には pandas・GeoPandas を用いています。

</section>
</main>
