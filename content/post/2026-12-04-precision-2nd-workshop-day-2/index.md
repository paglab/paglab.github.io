---
title: 'PRECISION 2nd Workshop, Day 2: From Field Trials to Hands-on SCOPE'
subtitle: 'Five talks by the PRECISION project team and a hands-on SCOPE session at the TUM research station Dürnast'
summary: 'The second day of the PRECISION 2nd Workshop brought five talks by the project team from IBLA, TUM and the University of Luxembourg on two contrasting field seasons, nitrogen use efficiency, canopy-to-leaf scaling, hyperspectral pixel geolocation and deep learning classification, and closed with a hands-on SCOPE session led by Egor Prikaziuk at Dürnast.'
authors:
- admin
tags:
- PRECISION
- Workshop
- Hyperspectral
- Remote sensing
- Radiative transfer model (RTM)
- AI
- Deep Learning
- UAV
- Nitrogen use efficiency
- Precision Agriculture
- Crop Nitrogen Management
- Wheat
categories:
- Events
- Conference
date: '2026-12-04T18:00:00Z'
featured: true
draft: false

image:
  filename: precision2_day2_morning_room.jpg
  caption: 'A full seminar room on Friday morning, as Thorsten Ruf opens the day with the environmental cost of reactive nitrogen.'
  focal_point: 'center'
  preview_only: false

projects: [precision]
---

On **Friday, 4 December 2026**, the second day of the [**PRECISION 2nd Workshop: Hyperspectral Remote Sensing & AI in Agriculture**](/event/2026-12-03-precision-workshop/) was dedicated to the PRECISION project itself. In the morning, the project team from **IBLA**, **TUM** and the **University of Luxembourg** presented their latest work in five talks on the Weihenstephan campus, with colleagues joining online. In the afternoon, **Dr. Egor Prikaziuk** (University of Twente, ITC) led a hands-on SCOPE session for students at the TUM research station Dürnast.

## Five Talks from the Project Team

### Looking back at the 2025/2026 field season

**Dr. Thorsten Ruf** (Institute for Organic Agriculture and Agroecology Luxembourg, IBLA) opened the day with *Looking back to the field season 2025/2026*. He set the scene with the environmental cost of reactive nitrogen, from nitrogen surpluses across Germany to groundwater sources in Luxembourg that exceed the EU nitrate limit for drinking water. As the project's practice partner, IBLA coordinates the field trials on organic and conventional farms in Luxembourg and samples plants and soil alongside the drone flights to provide ground truth. The two seasons could hardly have been more different: 2025 was moderate and favourable for crops, whereas 2026 brought severe drought and heat. Biomass on the sandy site stayed low and yields fell, while grain protein rose. His data also traced nitrogen dilution, with whole-plant nitrogen content falling from about 3% early in the season to about 0.5% as biomass grew. Because soils and rainfall can differ over short distances, he recommended small weather stations at the trial sites in future projects.

![Thorsten Ruf introducing IBLA, the Institute for Organic Agriculture and Agroecology Luxembourg.](precision2_day2_talk1_ruf.jpg)

### From cultivar-agnostic to cultivar-aware NUE phenotyping

[**Dr. Anirudh Belwalkar**](/author/dr.-anirudh-belwalkar/) (TUM) presented *From Cultivar-Agnostic to Cultivar-Aware: High-Throughput Phenotyping of Nitrogen Use Efficiency in Winter Wheat Using UAV Hyperspectral Imagery*. **Nitrogen use efficiency (NUE)** measures how effectively a crop turns applied nitrogen into harvestable biomass, yet most models ignore that cultivars differ in canopy structure and nitrogen use. He showed how UAV hyperspectral imagery can be used to estimate NUE in winter wheat, comparing cultivar-agnostic with cultivar-aware models. In the discussion, Jochem Verrelst stressed that robustness, for instance across years and plots, matters more than optimising for accuracy alone.

![Anirudh Belwalkar on the nitrogen efficiency gap and its environmental cost.](precision2_day2_talk2_belwalkar.jpg)

### Canopy-to-leaf scaling with spectral invariants

[**Wuhua Wang**](/author/wuhua-wang/) (TUM) followed with *Spectral-Invariant Canopy-to-Leaf Scaling for Winter Wheat Leaf Nitrogen Estimation*. Canopy reflectance mixes leaf optical properties with canopy structure, which blurs the leaf biochemistry signal that nitrogen estimation relies on. Building on spectral invariant theory (Knyazikhin et al., 2013), he presented a physically based canopy-to-leaf transformation that reduces canopy structural effects, with the aim of improving leaf nitrogen estimation in winter wheat.

![Wuhua Wang presenting spectral invariant theory as a canopy-to-leaf transformation, in front of a full room.](precision2_day2_talk3_wang.jpg)

### Where does a hyperspectral pixel land?

**Dr. Addisu Hunegnaw** (University of Luxembourg) asked *Where does a hyperspectral pixel land on a growing wheat crop?*, in joint work with Prof. Rebecca Teferle. Where a pixel lands depends on the surface it is projected onto, and over a growing crop, the bare-earth terrain and the canopy surface differ. He showed the NDVI of the same spectra placed on the 2024 terrain model and on the LiDAR surface of the same day (1 June), at 3 m by 3 m, and the difference between the two; in this example, the median shift was 16 cm.

![Addisu Hunegnaw presenting the NDVI of the same spectra on the terrain, on the canopy and their difference.](precision2_day2_talk4_hunegnaw.jpg)

### Deep learning for hyperspectral image classification

**Salena Akter** (University of Luxembourg) closed the series of talks with *Hyperspectral Image Classification Using a Deep Learning Framework*. Hyperspectral crop classification can support the monitoring of crop health and growth stages, weed detection and a more targeted use of fertilisers and pesticides. The data, however, come with high dimensionality, redundant and noisy bands, mixed pixels and few labelled samples. Her model, still under development, extracts multi-scale spectral features and spatial features in separate modules and combines them through attention mechanisms and a transformer. First results on the Indian Pines benchmark, an airborne hyperspectral dataset with 16 classes, are promising. The discussion asked whether a model trained on 20 m pixels can transfer to finer resolutions, since weeds are much smaller than such a pixel.

![Salena Akter on why hyperspectral image classification matters in agriculture.](precision2_day2_talk5_akter.jpg)

## Hands-on SCOPE at Dürnast

In the afternoon, the workshop moved to the TUM research station Dürnast, where **Dr. Egor Prikaziuk** led a hands-on session on the SCOPE model, mainly for students. On the chalkboard, he built up the model from input to output. Leaf pigments, water and other constituents go into **FLUSPECT**, which simulates leaf reflectance, transmittance and fluorescence. Absorbed light and CO₂ drive the **biochemical** module, with photosynthesis following the Farquhar–von Caemmerer–Berry (FvCB) model and stomatal conductance the Ball–Berry model. The **energy balance** then turns net shortwave and longwave radiation into transpiration and heat fluxes. Participants followed along on their own laptops, and the session ran until five o'clock, ending with a group photo in front of the chalkboard.

![Egor Prikaziuk walking participants through SCOPE in the seminar room at Dürnast.](precision2_day2_scope_session.jpg)

## Thanks

With this, the PRECISION 2nd Workshop came to an end: two days of talks, deep discussions and hands-on work that brought guest researchers, the project team and students together. Read about [Day 1](/post/2026-12-03-precision-2nd-workshop-day-1/), with talks by Jochem Verrelst, Jianbo Qi, Egor Prikaziuk and Kang Yu, and see the full programme on the [event page](/event/2026-12-03-precision-workshop/). This 2nd workshop built on the first PRECISION workshop, [*Hyperspectral Remote Sensing and AI in Agriculture*](/post/2026-02-06-uni-lu-workshop-hyperspectral-ai-in-ag/), held at the University of Luxembourg in February 2026.

Many thanks to Thorsten, Anirudh, Wuhua, Addisu and Salena for their talks, and to Egor for staying on for a second day to lead the hands-on session. Thanks also to our partners at the University of Luxembourg and IBLA, to [Dr. Anirudh Belwalkar](/author/dr.-anirudh-belwalkar/) and [Wuhua Wang](/author/wuhua-wang/) for coordinating the workshop at the TUM research station Dürnast, and to everyone in the room and online. The workshop is part of the [PRECISION project](/project/precision/), funded by the Luxembourg National Research Fund (FNR) and the Ministry of Agriculture, Viticulture and Rural Development (MAVDR).

![Participants of the hands-on SCOPE session with Dr. Egor Prikaziuk at the TUM research station Dürnast, in front of a chalkboard that builds up the model from input to output.](precision2_day2_group_photo.jpg)

*— TUM Precision Agriculture Lab*
