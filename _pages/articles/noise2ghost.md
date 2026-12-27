---
title: "Noise2Ghost: Self-supervised Ghost Imaging Reconstruction"
permalink: /ghost_imaging/noise2ghost/
layout: single
author_profile: false
sidebar:
  nav: "ghost_imaging"

classes: wide
tags: [ghost-imaging, deep-learning, denoising, XRF-GI]
---

## Overview

Ghost imaging (GI) is particularly attractive for dose-sensitive samples, like biological specimens and batteries.
However, the signals from these samples can be very weak, especially in nano-scale X-ray fluorescence (XRF) imaging, and the resulting noise degrades the reconstructed images.

Deep-learning methods are very effective at removing noise, but they usually learn from clean reference images, which are rarely available for these samples.
Noise2Ghost (N2G) <a href="/publications/#J19">[J19]</a> is a self-supervised method: it only needs the noisy acquisition itself.

## How It Works

<div style="display: inline-block; text-align: center; width: 100%">
  <p>
    <img src="/assets/images/noise2ghost_fig1.png" alt="Schematic of the Noise2Ghost method: partitioning, training, and prediction" style="width: 85%">
  </p>
  <p>
    <b>Figure 1</b>: Schematic representation of Noise2Ghost: (<b>a</b>) partitioning of the realizations, and creation of the partial
    reconstructions; (<b>b</b>) self-supervised training; and (<b>c</b>) prediction of the final reconstruction.
  </p>
</div>

1. **Partitioning**: the acquired realizations are split into subsets, and each subset is reconstructed separately. These partial reconstructions represent the same sample, but each of them has different noise.
2. **Training**: a convolutional neural network (CNN) receives a partial reconstruction, and learns to produce an image that fits the measurements of the *other* subsets. The noise of one subset cannot predict the noise of the others, so the network learns the sample and discards the noise.
3. **Prediction**: the final image is the average of the network outputs for all the partial reconstructions.

<details markdown="1">
<summary>How does it differ from other denoising methods?</summary>

Noise2Ghost builds on the ideas of Noise2Noise and of the deep image prior.
Methods like Noise2Void and Noise2Inverse work on already reconstructed images, so they cannot deal with the artifacts that arise from acquiring fewer realizations than pixels.
Noise2Ghost compares its predictions directly with the measured signals, which allows the network and the regularization to also address these artifacts.

</details>

## Results and Implications

We compared Noise2Ghost with other methods that do not need reference data: Total Variation (TV) minimization, GIDC (based on the deep image prior), and implicit neural representations (INR).
On synthetic data, it improves the peak signal-to-noise ratio (PSNR) by 1–2 dB, and it better preserves the resolution as the noise increases.

We also tested it on real XRF-GI data of copper wires, acquired at the beamline ID19 of the ESRF, from which we simulated lower doses.

<div style="display: inline-block; text-align: center; width: 100%">
  <p>
    <img src="/assets/images/noise2ghost_fig2.png" alt="Reconstructions of two copper wires with TV, GIDC, INR, and Noise2Ghost at decreasing doses" style="width: 90%">
  </p>
  <p>
    <b>Figure 2</b>: XRF-GI reconstructions of two Cu wires: (<b>a</b>) comparison of the methods at decreasing doses (from top to
    bottom); (<b>b</b>) X-ray transmission image; and (<b>c</b>) segmentation of the Cu wires.
  </p>
</div>

The structural similarity index (SSIM, higher is better) shows how the reconstructions degrade with the dose.
Each method is compared against its own high-dose reconstruction:

| Dose  |  TV   | GIDC  |  INR  | Noise2Ghost |
| :---- | ----: | ----: | ----: | ----------: |
| 100%  | 0.680 | 0.721 | 0.771 |   **0.933** |
| 12.9% | 0.319 | 0.315 | 0.389 |   **0.796** |
| 2.6%  | 0.192 | 0.217 | 0.182 |   **0.501** |

For the same image quality at low doses, we estimate that Noise2Ghost could reduce the acquisition time or the delivered dose by a factor of around 1.5–2, compared to the best existing unsupervised methods.
It also widens the range of doses where GI offers an advantage over pencil-beam scanning.

## Code and Data

- **Code**: [noise2ghost on GitHub](https://github.com/CEA-MetroCarac/noise2ghost)
- **Data**: [XRF-GI dataset on Zenodo](https://doi.org/10.5281/zenodo.7828494) <a href="/publications/#D3">[D3]</a>

## References

For more detailed information, please refer to the original publication <a href="/publications/#J19">[J19]</a>, which is also the source of the figures:
- Manni, M., Karpov, D., Batenburg, K. J., Shwartz, S., & Viganò, N. (2026). Noise2Ghost: self-supervised deep convolutional reconstruction for ghost imaging. *Optics Express*, 34(13), 24787–24804. [DOI: 10.1364/OE.596142](https://doi.org/10.1364/OE.596142)

See also the related conference paper <a href="/publications/#C12">[C12]</a>.
