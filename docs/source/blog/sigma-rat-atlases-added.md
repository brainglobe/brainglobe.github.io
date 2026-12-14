---
blogpost: true
date: December 14, 2026
author: Amirreza Bahramani
location: London, United Kingdom
category: brainglobe
language: English
---

# SIGMA rat brain atlases added to BrainGlobe

Two SIGMA rat brain atlases have been added to BrainGlobe, bringing ex-vivo and in-vivo MRI references for Wistar rats (_Rattus norvegicus_) into the BrainGlobe ecosystem.

Originally introduced by [Barrière et al. (2019)](https://doi.org/10.1038/s41467-019-13575-7), SIGMA provides population-based templates for studying rat brain anatomy and function. We have packaged both anatomical atlases from [SIGMA version 2](https://zenodo.org/records/10635831), each with its own MRI reference, anatomical annotations and meshes.

![Sagittal sections through the SIGMA ex-vivo MRI reference with translucent anatomical annotations](./images/sigma-exvivo-rat-sagittal.gif)

**Figure 1. Sagittal sections through the SIGMA ex-vivo atlas at 90 µm isotropic resolution, from right to left. Anatomical annotations are overlaid on the MRI reference at 25% opacity. Scale bar: 2 mm.**

Both atlases contain 222 anatomical region labels, with the [Waxholm v4](https://doi.org/10.1038/s41592-023-02034-3) parcellation registered to the respective SIGMA templates. This is the updated SIGMA v2 annotation, which replaces the Waxholm–Tohoku combination described in the original 2019 paper. BrainGlobe preserves the source region identities and colours, includes the Waxholm anatomical hierarchy, and provides meshes for visualisation of individual regions and their parent structures.

## Ex-vivo SIGMA atlas

The ex-vivo atlas provides the finer of the two MRI references, at 90 µm isotropic resolution. Its T2*-weighted reference comes from fixed specimens scanned with the brains inside the skull. The atlas includes the full-head MRI reference supplied with the SIGMA v2 anatomical annotation.

* **Atlas name:** `sigma_exvivo_rat_90um`
* **Template space:** ex-vivo SIGMA v2
* **Coverage:** whole-brain anatomical annotations, including grey matter, white matter and the ventricular system

## In-vivo SIGMA atlas

The in-vivo atlas provides a T2-weighted reference at 150 µm isotropic resolution, built from scans of living animals. It also includes grey matter, white matter and cerebrospinal fluid (CSF) probability maps aligned to the MRI reference. These maps describe the probability of each tissue class at each location and can serve as priors for tissue segmentation.

* **Atlas name:** `sigma_invivo_rat_150um`
* **Template space:** in-vivo SIGMA v2
* **Coverage:** the same 222 anatomical region identities in the in-vivo reference anatomy
* **Additional references:** grey matter, white matter and CSF probability maps

![Sagittal sections through the SIGMA in-vivo MRI reference with translucent anatomical annotations](./images/sigma-invivo-rat-sagittal.gif)

**Figure 2. Sagittal sections through the SIGMA in-vivo atlas at 150 µm isotropic resolution, from right to left. Anatomical annotations are overlaid on the MRI reference at 25% opacity. Scale bar: 2 mm.**

The two atlases retain their own template–annotation pairings and supplied voxel sizes. Choose the reference appropriate to your imaging data; their shared region names do not imply that coordinates are interchangeable. Both MRI references include tissue surrounding the annotated brain.

## How do I use the new atlases?

You can explore either atlas in your browser using Neuroglancer:

* [View the ex-vivo SIGMA atlas](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/sigma_exvivo_rat.json).
* [View the in-vivo SIGMA atlas](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/sigma_invivo_rat.json).

For local analysis and visualisation:

* Install BrainGlobe ([instructions](/documentation/index)). These atlases use Atlas API v3; update an existing installation with `pip install -U brainglobe-atlasapi`.
* Open napari and follow our [download tutorial](/tutorials/manage-atlases-in-GUI.md), selecting `sigma_exvivo_rat_90um` or `sigma_invivo_rat_150um`.
* Run `napari -w brainrender-napari` and explore the reference images, annotations and meshes as described in our [visualisation tutorial](/tutorials/visualise-atlas-napari).

You can also load both atlases in Python:

```python
from brainglobe_atlasapi import BrainGlobeAtlas

exvivo = BrainGlobeAtlas("sigma_exvivo_rat_90um")
invivo = BrainGlobeAtlas("sigma_invivo_rat_150um")
```

Please cite both [Barrière et al. (2019)](https://doi.org/10.1038/s41467-019-13575-7), for the SIGMA resources, and [Kleven et al. (2023)](https://doi.org/10.1038/s41592-023-02034-3), for the Waxholm annotations, when using these atlases.

## Why are we adding new atlases?

A fundamental aim of BrainGlobe is to make brain atlases accessible across species, so researchers can use common analysis and visualisation tools. These SIGMA atlases extend the available rat references with population-based ex-vivo and in-vivo MRI templates. If you would like to contribute a similar atlas, please [get in touch](/contact).
