---
layout: profile
title: Hideki Hayashi
lang: en
---

<header class="hero" markdown="1">
<div class="masthead" markdown="1">
<div markdown="1">

# Hideki Hayashi

PhD student at Nara Institute of Science and Technology (NAIST), Japan

</div>
<nav aria-label="Links" markdown="1">

- [日本語](index.md)
- [GitHub](https://github.com/kkkyk373)
- [LinkedIn](https://www.linkedin.com/in/hideki-hayashi-8696702b6/)

</nav>
</div>

I study how to estimate travel demand when the data we collect depend on the service we provide.
{: .lead}

A bike station with no bikes records no rentals, even if dozens of people walk away. I use statistical models and machine learning to study what we can infer from these incomplete records and how those estimates could inform fleet allocation.
{: .intro}

{% include stockout-figure.html
c_name="Station C" c_times="Rentals 8:01, 8:03, 8:05" c_note="Ran out after five minutes"
d_name="Station D" d_times="Rentals 8:20, 8:42, 8:59" d_note="Ran out after 59"
key_stock="Bikes left (from three)" key_rental="Rental" key_unobserved="Demand went unobserved"
caption="One hour with no returns or restocking. Times and counts are made up for illustration."
%}

</header>
<main markdown="1">
<section class="section" markdown="1">

## Selected research

<div class="columns columns-featured" markdown="1">
<div class="study" markdown="1">

### Estimating demand when bikes run out

**[JSAI 2026 全国大会優秀賞](https://www.ai-gakkai.or.jp/about/award/jsai_award-conf/) · Poster session**
{: .award}

Suppose two stations each rented out their last three bikes in an hour. One ran out after five minutes, the other after 59. Rental counts alone hide how long demand went unobserved.

We proposed QSTMF, which uses the timing of rentals and the waiting times of bikes still available at the end of each interval. A low-rank model shares information across stations and time slots, including those with no initial inventory.

[QSTMF: Censored Demand Prediction via Survival Analysis with Locally Stationary Poisson Arrivals and Low-Rank Structure](https://doi.org/10.11517/pjsai.JSAI2026.0_1YinB17)  
Hideki Hayashi and Kazushi Ikeda · JSAI 2026 · June 2026
{: .links}

</div>
<div class="result" markdown="1">

{% include mae-bars.html baseline="Count-NMF" %}

In a simulation with 30 stations and 148 time slots, QSTMF reconstructed demand intensity with a mean absolute error of **0.974**, compared with **1.783** for Count-NMF. The simulation used random inventory allocation. An open question is how well the method works when operators allocate bikes based on expected demand.

</div>
</div>
</section>
<section class="section" markdown="1">

<div class="columns" markdown="1">
<article class="study" markdown="1">

![](assets/img/region-transfer.svg)

### Transferring mobility models between regions

Which regions provide useful training data for predicting commuting flows in a new area? I use optimal transport to compare the structure of regional graphs and study how the choice of source region affects prediction error.

[Mobility Demand Prediction by Graph Transfer through Optimal Transport](https://jglobal.jst.go.jp/detail?JGLOBAL_ID=202602217326348288)  
Hideki Hayashi, Hirotaka Kaji and Kazushi Ikeda · 第38回自律分散システム・シンポジウム · February 2026
{: .source}

</article>
<article class="study" markdown="1">

![](assets/img/origin-destination.svg)

### How trip origins and destinations change throughout the day

We extended latent Dirichlet allocation to model departure times, origins and destinations jointly. Using New York City’s Citi Bike data, we identified distinct patterns around transit stations on weekday mornings and near parks and ferry terminals on weekend afternoons.

[Dynamic Origin-Destination Distribution Estimation with Extended LDA Model](https://doi.org/10.11517/pjsai.JSAI2025.0_1F3OS40a02)  
Hideki Hayashi, Hirotaka Kaji and Kazushi Ikeda · JSAI 2025 · May 2025
{: .source}

</article>
</div>
</section>
<section class="experience" markdown="1">

## Experience

Kyoto University
: Research assistant, May 2023 – March 2026. I generated, processed and analyzed large-scale mobility data.

AI engineering internship
: I built a Python pipeline that extracts information from experimental materials and slides and uses a language model to draft technical reports.

[NAIST Granite Program](https://naist-granite.jp/)
: Selected for doctoral research support in April 2026.

I use PyTorch and NumPy for statistical modeling, scikit-learn for predictive baselines, and pandas and GeoPandas for mobility data analysis.

</section>
</main>
