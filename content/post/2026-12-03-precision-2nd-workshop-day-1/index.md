---
title: 'PRECISION 2nd Workshop, Day 1: Where Physics Meets AI for Plant Traits'
subtitle: 'Four invited talks on radiative transfer, machine learning and crop nitrogen, and discussions until well after dark'
summary: 'The first day of the PRECISION 2nd Workshop at TUM brought four talks by Jochem Verrelst, Jianbo Qi, Egor Prikaziuk and Kang Yu on hybrid nitrogen retrieval, 3D radiative transfer, the SCOPE model and physics-informed AI for fertilizer recommendations, followed by in-depth discussions until well after dark.'
authors:
- admin
tags:
- PRECISION
- Workshop
- Hyperspectral
- Remote sensing
- Radiative transfer model (RTM)
- AI
- Precision Agriculture
- Crop Nitrogen Management
- Wheat
categories:
- Events
- Conference
date: '2026-12-03T18:00:00Z'
lastmod: '2026-12-04T12:00:00Z'
featured: true
draft: false

image:
  filename: precision2_day1_group_photo.jpg
  caption: 'Speakers and participants on the first day of the PRECISION 2nd Workshop, with Prof. Rebecca Teferle (University of Luxembourg) and further colleagues joining online.'
  focal_point: 'center'
  preview_only: false

projects: [precision]
---

On **Thursday, 3 December 2026**, the TUM Precision Agriculture Lab opened the [**PRECISION 2nd Workshop: Hyperspectral Remote Sensing & AI in Agriculture**](/event/2026-12-03-precision-workshop/), organised together with the **University of Luxembourg** at the TUM School of Life Sciences in Freising. The first day brought four invited talks by **Dr. Jochem Verrelst** (University of Valencia), **Prof. Jianbo Qi** (Beijing Normal University, online), **Dr. Egor Prikaziuk** (University of Twente, ITC) and **Prof. Kang Yu** (TUM). Researchers and students filled the seminar room, and **Prof. Rebecca Teferle** (University of Luxembourg) and further colleagues joined online.

It became a full and insightful afternoon. Every talk was followed by a long round of in-depth questions, and the discussion carried on until well after dark.

## Four Talks, One Common Thread

### Bridging physics and machine learning for plant trait retrieval

**Dr. Jochem Verrelst** (Image Processing Laboratory, University of Valencia) opened the afternoon with *Bridging physics and ML for vegetation nitrogen retrieval: From hyperspectral protein-sensitive retrievals to operational crop nitrogen monitoring*. His central message: data-driven learning captures subtle nonlinear spectral patterns, physically based modelling imposes biochemical and structural constraints, and hybrid RTM–ML retrieval combines the strengths of both, with nitrogen as a demanding test case. He showed why hybrid **Gaussian process regression (GPR)** is attractive: it learns nonlinear spectral–nitrogen relationships, returns predictive distributions with uncertainty estimates instead of single values, and, through automatic relevance determination and active learning, identifies the most informative wavelengths and samples.

He was equally clear about the critical weakness of hybrid models. Simulations rest on idealised assumptions, while real observations add sensor noise, heterogeneous fields and unseen conditions. The resulting **domain shift** can bias retrievals and make uncertainties look overly optimistic, so bridging this sim-to-real gap as well as the leaf-to-canopy gap is key to operational nitrogen monitoring.

![Jochem Verrelst presenting the central message of his talk: hybrid RTM–ML combines data-driven learning with physically based modelling for nitrogen retrieval.](precision2_day1_talk1_verrelst.jpg)

### 3D radiative transfer of heterogeneous canopies with LESS

Joining online from Beijing, where it was already late in the evening, **Prof. Jianbo Qi** (Beijing Normal University) presented *LESS: 3D Radiative Transfer Modeling of Heterogeneous Vegetation Canopies and Its Remote Sensing Applications*. Starting from the question of how to establish quantitative relationships between remote sensing observations and vegetation parameters, he introduced **LESS**, the ray-tracing-based 3D radiative transfer model developed at Beijing Normal University since 2013, with its graphical interface and Python SDK.

A series of case studies showed what 3D simulation adds: validating FPAR retrievals, generating training samples for deep learning, evaluating a hyperspectral LiDAR instrument for forest disease detection, estimating chlorophyll content in apple orchards and LAI in maize, and simulating the photosynthesis of heterogeneous canopies. He also previewed **LESS 3.0**, which adds a full energy balance, and **LESS-World**, "a radiative digital twin of the observable Earth" for virtual satellite imaging. His take-home message: 3D radiative transfer models are increasingly needed to understand how solar radiation interacts with complex canopies, and high-resolution observations such as UAV imagery make 3D particularly important.

![Jianbo Qi presenting LESS online from Beijing, opening with the question of why we need radiative transfer models.](precision2_day1_talk2_qi.jpg)

### The SCOPE model for plant stress and evapotranspiration

**Dr. Egor Prikaziuk** (Faculty ITC, University of Twente) presented *The SCOPE model and its applications to plant stress and evapotranspiration*. After introducing ITC and its working groups on food security and precision agriculture, he took the audience deep into **SCOPE** (Soil Canopy Observation of Photosynthesis and Energy fluxes), the model he co-develops. SCOPE couples radiative transfer with photosynthesis and the energy balance to simulate reflectance, chlorophyll fluorescence, thermal radiation and fluxes. Along the way, he explained the plant physiology behind these signals, from the fate of light absorbed by chlorophyll to the xanthophyll cycle behind the photochemical reflectance index (PRI).

From the literature, he reviewed six ways SCOPE is used to study stress, and he pointed to **gaps worth filling**: SCOPE simulates PRI, yet only two stress studies use it; no study combines SIF, thermal data and evapotranspiration to detect stress independently; the split between transpiration and soil evaporation remains untested; and each stress formulation has so far been tested at a single site and season. He closed with an invitation to contribute to the special issue *Precision Agriculture: A PANGEOS COST Action Perspective* in the journal *Precision Agriculture* (Springer).

![Egor Prikaziuk introducing the structure of SCOPE 2.0: radiative transfer and fluxes at leaf, soil and canopy level.](precision2_day1_talk3_prikaziuk.jpg)

### From crop nitrogen status to fertilizer recommendations

[**Kang Yu**](/author/prof.-dr.-kang-yu/) closed the series of talks with *From Remote Sensing of Crop Nitrogen Status to Fertilizer Recommendations: A Physics-Informed AI Framework for Winter Wheat*, presenting joint work with [Dong Bai](/author/dong-bai/), [Dong Li](/author/dr.-dong-li/), [Ali Mokhtari](/author/ali-mokhtari/) and [Xuefeng Xu](/author/xuefeng-xu/). Every in-season nitrogen split is a decision under uncertainty: too little costs yield and grain protein, too much leads to nitrate leaching and N₂O losses. Common practice falls short in four ways. A nitrogen status is not yet a dose. Biomass is held fixed when using NNI, although added nitrogen also grows the crop and dilutes its nitrogen. Early in the season, soil and plants share a pixel. And a single recommended rate hides how certain it is.

The **physics-informed AI framework** addresses these gaps by combining physics (the PROSAIL model) for plant nitrogen, machine learning on Sentinel-2 data for biomass, and a Bayesian critical nitrogen dilution curve (CNDC) fitted per site. The nitrogen requirement for the second and third split thus comes as a probability range rather than a single number, which translates into clear decisions: apply, apply with care, or withhold. The approach builds on multi-year large-plot trials at Dürnast and Roggenstein. Next steps include Sentinel-1/2 gap filling across Germany, local and regional critical nitrogen curves, benchmarks against crop models such as APSIM and DSSAT, and field trials of the recommended rates.

![Kang Yu explaining why in-season nitrogen decisions are hard: every split is a decision made under uncertainty.](precision2_day1_talk4_yu.jpg)

## Deep Questions and Open Discussions

What made the afternoon special was the discussion. The questions went deep, and the room had a truly scientific atmosphere. Several threads connected the four talks: how to combine physical models with machine learning, how to quantify uncertainty and turn it into decisions, how to close the gap between simulated and real observations, and when canopy structure and plant physiology matter for what a sensor sees or what a model predicts.

![A full seminar room throughout the afternoon, here during Egor Prikaziuk's talk on SCOPE.](precision2_day1_seminar_room.jpg)

![Questions from the floor: every talk was followed by an in-depth discussion.](precision2_day1_discussion.jpg)

The final discussion continued well after dark outside, with colleagues still connected online. It was exactly the kind of open exchange the PRECISION workshops are meant for.

![Still discussing after dark, with online participants on the screen.](precision2_day1_discussion_after_dark.jpg)

## What's Next

The second day (4 December) is dedicated to the PRECISION project itself. The project team from TUM, the University of Luxembourg and IBLA presents its latest work, and Dr. Egor Prikaziuk leads a hands-on SCOPE session for students at the TUM research station Dürnast. Read about the second day in our [Day 2 post](/post/2026-12-04-precision-2nd-workshop-day-2/). The full programme is on the [event page](/event/2026-12-03-precision-workshop/). This 2nd workshop builds on the first PRECISION workshop, [*Hyperspectral Remote Sensing and AI in Agriculture*](/post/2026-02-06-uni-lu-workshop-hyperspectral-ai-in-ag/), held at the University of Luxembourg in February 2026.

## Thanks

Many thanks to Jochem, Jianbo and Egor for their inspiring talks and for giving so generously of their time, Jianbo late into his evening in Beijing. Thanks also to our partners at the University of Luxembourg, to [Dr. Anirudh Belwalkar](/author/dr.-anirudh-belwalkar/) and [Wuhua Wang](/author/wuhua-wang/) for coordinating the workshop, to [Jingcheng Zhang](/author/jingcheng-zhang/), [Shuai Yang](/author/shuai-yang/) and colleagues for the photos, and to everyone in the room and online who made it such an engaging afternoon. The workshop is part of the [PRECISION project](/project/precision/), funded by the Luxembourg National Research Fund (FNR) and the Ministry of Agriculture, Viticulture and Rural Development (MAVDR).

*— TUM Precision Agriculture Lab*
