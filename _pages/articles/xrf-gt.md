---
title: "X-ray Fluorescence Ghost Tomography"
permalink: /ghost_imaging/xrf-gt/
layout: single
author_profile: false
sidebar:
  nav: "ghost_imaging"

classes: wide
tags: [ghost-imaging, tomography, x-ray fluorescence, XRF-CT, XRF-GI]
---

## Overview

X-ray fluorescence (XRF) tomography maps the chemical elements of a sample in 3D.
With a pencil beam, the entire field of view must be scanned point by point at every rotation angle, which scales poorly with the sample size and the resolution.

In <a href="/publications/#J21">[J21]</a>, we demonstrate X-ray fluorescence ghost tomography (XRF-GT) with a *direct* volumetric reconstruction.
We reconstructed a volume of 164 × 164 × 105 voxels (2.8 million) from only 400 structured illuminations per angle.
A pencil-beam scan on the same grid would need 17,220 beam positions per angle: 43 times more.

## Experimental Setup

The experiment was performed at the beamline ID19 of the ESRF, and it extends the [XRF ghost imaging setup](/ghost_imaging/xrf-gi/) with a rotation of the sample.
A mask made of randomly distributed tungsten powder structures the beam, which illuminates the whole sample.
A silicon drift detector (SDD) records the XRF spectra, while a 2D detector records the transmitted beam.

<div style="display: inline-block; text-align: center; width: 100%">
  <p>
    <img src="/assets/images/xrf-gt_fig1.jpg" alt="XRF ghost tomography setup: a mask structures the beam that illuminates a rotating object, with an XRF detector on the side and a 2D detector behind" style="width: 70%">
  </p>
  <p>
    <b>Figure 1</b>: Schematic of the experimental setup. The transmitted intensity and the emitted fluorescence are acquired
    simultaneously, as the sample rotates.
  </p>
</div>

The sample contained copper wires, zirconium sheets, and silver particles, embedded in epoxy resin.

<details markdown="1">
<summary>Acquisition parameters</summary>

* **Beam**: broadband, centered at 35 keV, 2 mm × 1.2 mm
* **Mask**: tungsten powder (50 to 250 µm particles), translated in 0.06 mm steps, for a total of 900 realizations
* **Angles**: 552 over 360°, binned to 276 for the reconstruction
* **XRF exposure**: 0.1 s per angle
* **Sample**: Cu wires (40 µm diameter), Zr sheets (20 µm thick), Ag particles (up to 45 µm)

</details>

## Direct Volumetric Reconstruction

The conventional approach has two steps: it reconstructs a ghost image for each angle independently, and then it computes a tomographic reconstruction from these images.
We instead recover the 3D volume by solving one single inverse problem, which includes the measurements from all the angles.

<div style="display: inline-block; text-align: center; width: 100%">
  <p>
    <img src="/assets/images/xrf-gt_fig2.jpg" alt="Workflow comparison between the two-step and the direct reconstruction" style="width: 80%">
  </p>
  <p>
    <b>Figure 2</b>: Comparison of the reconstruction procedures: (<b>a</b>) two-step; and (<b>b</b>) direct.
  </p>
</div>

The advantage comes from where we enforce sparsity.
A 3D elemental distribution is typically far sparser than its projections, so applying the Total Variation (TV) regularization to the volume itself allows us to use fewer measurements.

## Results and Implications

The direct reconstruction recovers the Cu wires, Zr sheets, and Ag particles at their expected locations.

<div style="display: inline-block; text-align: center; width: 100%">
  <p>
    <img src="/assets/images/xrf-gt_fig3.jpg" alt="3D rendering of the reconstructed copper, zirconium, and silver distributions" style="width: 55%">
  </p>
  <p>
    <b>Figure 3</b>: Direct XRF-GT reconstruction of Cu (red), Zr (green), and Ag (blue) from 400 structured illuminations per
    angle, overlaid on the transmission tomogram (gray).
  </p>
</div>

Compared to the two-step approach, it presents a lower background and sharper features.
The measured feature widths (full width at half maximum, all ± 13 µm) are:

| Element | Direct | Two-step | Transmission |
| :------ | -----: | -------: | -----------: |
| Cu      |  30 µm |    70 µm |        44 µm |
| Zr      |  30 µm |    70 µm |        35 µm |
| Ag      |  20 µm |    50 µm |        33 µm |

Compression has a cost on quantification: the structures remain well preserved, but their intensity decreases with fewer realizations.
At 400 realizations, we recover around 65% (Cu), 85% (Zr), and 78% (Ag) of the intensity obtained with all the 900 realizations.

<div style="display: inline-block; text-align: center; width: 100%">
  <p>
    <img src="/assets/images/xrf-gt_fig4.png" alt="Plot of the recovered concentration against the number of masks, for copper, zirconium, and silver" style="width: 55%">
  </p>
  <p>
    <b>Figure 4</b>: Concentration recovery against the number of mask realizations, relative to the reconstruction with
    900 realizations.
  </p>
</div>

Larger or denser samples will also require correcting for the attenuation of the X-rays, which can be included directly in the reconstruction model.
These results open the way to 3D multi-element imaging within realistic beamtime and dose constraints.

## References

For more detailed information, please refer to the original publication <a href="/publications/#J21">[J21]</a>, which is also the source of the figures:
- Ben-Yehuda, A., Rack, A., Shwartz, S., & Viganò, N. (2026). Direct volumetric reconstruction for highly compressive X-ray fluorescence ghost tomography. *Optica*, 13(9), 1903–1908. [DOI: 10.1364/OPTICA.601674](https://doi.org/10.1364/OPTICA.601674)
