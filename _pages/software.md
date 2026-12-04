---
layout: page
permalink: /software/
title: software
description: I release the methods in my papers as maintained software.
nav: true
nav_order: 4
---

<img src="/assets/img/sleep/activity.svg" alt="GitHub activity of the last year drawn as a hypnogram" style="width:100%;height:auto;margin-bottom:1.5rem;">

## PhysioEx <small>*physiological signal explainer*</small>

{% include figure.liquid loading="eager" path="assets/img/projects/physioex.jpg" class="img-fluid rounded z-depth-1" %}

A PyTorch library that puts **12 clinical cohorts behind one declarative interface**, so that
training a state-of-the-art model on physiological signals takes one command and the effort goes
into explaining it. It fixes subject-wise splits and seeds, ships staging architectures and
pretrained encoders, and includes an explainability subsystem. About 46,500 lines across 207
modules, tested in CI on two Python versions and released automatically to PyPI. Described in
*Physiological Measurement* (2025). Thapa et al., *Nature Medicine* (2026), used models distributed
through PhysioEx as external-validation baselines.

[Docs](https://guidogagl.github.io/physioex/) ·
[PyPI](https://pypi.org/project/physioex/) ·
[GitHub](https://github.com/guidogagl/physioex) ·
[Paper](https://doi.org/10.1088/1361-6579/adaf73)

---

## ProtoSleepNet <small>*prototype-based interpretable sleep staging*</small>

{% include figure.liquid loading="lazy" path="assets/img/projects/protosleepnet_demo.jpg" class="img-fluid rounded z-depth-1" %}

The model classifies a sleep epoch by matching it against learned micro-structural patterns, and
those patterns are the explanation. Trained and evaluated on **11 polysomnography datasets and
12,317 subjects**. MIT licensed and built on PhysioEx, with pretrained weights on Hugging Face.
Published in *npj Digital Medicine* (2026). In the live demo you pick an epoch and see its nearest
prototype and the time–frequency evidence behind the match.

[**Live demo**](https://protosleepnet-demo.pages.dev) ·
[Docs](https://guidogagl.github.io/protosleepnet) ·
[GitHub](https://github.com/guidogagl/protosleepnet) ·
[Paper](https://doi.org/10.1038/s41746-026-03497-2)

---

## Spectral Gradients <small>*disentangled time–frequency attributions*</small>

{% include figure.liquid loading="lazy" path="assets/img/projects/spectralgradients.jpg" class="img-fluid rounded z-depth-1" %}

An attribution method that separates a network's evidence **in time** from its evidence **in
frequency**, so that an explanation over a physiological signal reads as "this rhythm, at this
moment" rather than as one undifferentiated heatmap. It combines progressive band ablation in the
frequency domain with path-integrated gradients, and is benchmarked against nine STFT-explainer
configurations on synthetic, audio, arrhythmia and sleep data. Submitted to *Pattern Recognition*,
with Prof. W. Samek (Fraunhofer HHI). The benchmark code and the per-sample results behind every
table are public; the method itself ships inside PhysioEx.

[Preprint](/assets/pdf/papers/gagliardi2026spectral.pdf) ·
[GitHub](https://github.com/guidogagl/spectralgradients) ·
[Zenodo](https://doi.org/10.5281/zenodo.22964216)
