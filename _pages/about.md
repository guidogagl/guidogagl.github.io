---
layout: about
title: about
permalink: /
subtitle: Young Research Group Leader, Medical AI · <a href='https://www.jku.at/'>Johannes Kepler University Linz</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>KFI MAI, Faculty of Medicine</p>
    <p>Johannes Kepler University Linz</p>
    <p>Linz, Austria</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 4 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

<style>
@media (min-width: 576px) { .profile { margin-top: -4rem; } }
.sleep-strip { clear: both; display: block; width: 100%; height: auto; margin: 1.5rem 0 0.5rem; }
.sleep-card { border: 1px solid var(--global-divider-color); border-radius: 14px;
  padding: 1rem 1.25rem; background: var(--global-card-bg-color); }
.sleep-card h4 { margin-top: 0; }
</style>

I build deep learning models for clinical neurophysiology that explain their own decisions, so that
clinicians can audit them and so that the explanations can tell us something new about disease.

I lead the Medical AI young research group at the KFI MAI, Johannes Kepler University Linz, and I
remain an affiliated researcher at [ESAT-STADIUS](https://www.esat.kuleuven.be/stadius/), KU Leuven,
with Prof. Maarten De Vos. I hold a dual PhD with honors from KU Leuven and the Universities of
Florence, Siena and Pisa (May 2026). Before that I spent six months at
[Fraunhofer HHI](https://www.hhi.fraunhofer.de/) in Berlin, in Prof. Wojciech Samek's department,
working on attributions for time–frequency data.

<img class="sleep-strip" src="/assets/img/sleep/site-strip.svg" alt="ProtoSleepNet explains four synthetic EEG epochs: evidence on the trace, matched prototype, AASM rule">

<div class="d-flex align-items-center mt-3 sleep-card">
<div class="flex-shrink-0" style="margin-right: 1.5rem;">
<a href="https://github.com/xmai-lab"><img src="/assets/img/logos/xmai.png" alt="XMAI Lab logo" width="96" height="96"></a>
</div>
<div class="flex-grow-1" markdown="1">
#### XMAI Lab

I am building **XMAI** (eXplainable Medical AI), a research group on explainable AI for biosignals
and clinical medicine, shared between MLPI (University of Pisa), KFI MAI (JKU Linz) and
ESAT-STADIUS (KU Leuven). Code and projects on [GitHub](https://github.com/xmai-lab).
</div>
</div>

<div class="d-flex align-items-center mt-3 sleep-card">
<div class="flex-shrink-0" style="margin-right: 1.5rem;">
<a href="/software/"><img src="/assets/img/logos/physioex.png" alt="PhysioEx logo" width="96" height="96" class="rounded-circle"></a>
</div>
<div class="flex-grow-1" markdown="1">
#### PhysioEx

The open-source PyTorch library my papers are built on: 12 clinical cohorts behind one
interface, staging models, pretrained encoders and explainability methods, released on PyPI.
ProtoSleepNet and Spectral Gradients ship on top of it.
[Docs](https://guidogagl.github.io/physioex/) · [GitHub](https://github.com/guidogagl/physioex)
</div>
</div>

<div class="mt-4"></div>

#### Research directions

**Trustworthiness.** Explaining the decision process, quantifying uncertainty so that a model can
abstain when the evidence is weak, and validating against clinical guidelines such as the AASM
scoring manual.

**Knowledge discovery.** Treating a well-performing model as a scientific instrument: its
explanations point to patterns in clinical data that were not known before, which can then be
tested as disease markers.

**Foundation models and agentic AI.** Foundation models for neurophysiological signals, and agentic
systems that ground language-model reasoning in clinical knowledge retrieved from verifiable
sources.
