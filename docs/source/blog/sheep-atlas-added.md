---
blogpost: true
date: December 16, 2026
author: Jung Woo Kim
location: London, United Kingdom
category: brainglobe
language: English
---

# The first brain atlas for the domestic sheep, _Ovies aries_, has been added to BrainGlobe

[Williams et al.](https://doi.org/10.1021/acschemneuro.4c00561) have created a stereotaxic grey matter atlas for the domestic sheep, originally to study brain abnormalities in a Huntington's Disease model. The template for this atlas was created by [Nitzsche et al.](https://doi.org/10.3389/fnana.2015.00069) by averaging the T1-weighted MRI images of 16 Merino sheep, which was manually segmented to produce this grey matter atlas. This atlas is now available through the BrainGlobe Atlas API, and is the first sheep brain atlas to be added to BrainGlobe. 

- **Atlas name:** `williams_sheep_500um`
- **Resolution:** 500 µm isotropic
- **Modality:** MRI (T1w)

![Williams sheep brain atlas rotating in space](./images/williams_sheep_rotation.gif)

**Figure 1. 3D rendering of the sheep brain atlas rotating in space.**

## How do I use the new atlas?

You can use the Williams sheep brain atlas for analysis and visualisation like other BrainGlobe atlases. To visualise the atlases, you can either open them in Neuroglancer for viewing in the browser at:
* [`williams_sheep_500um`](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/williams_sheep.json)

or you can view them locally:

* Install BrainGlobe ([instructions](/documentation/index))
* Open napari and follow the steps in our [download tutorial](/tutorials/manage-atlases-in-GUI.md) for `williams_sheep_500um`
* Visualise the different parts of the atlas as described in our [visualisation tutorial](/tutorials/visualise-atlas-napari)

The end result will look something like Figure 2.

![Williams sheep brain atlas visualised in napari](./images/williams_sheep_napari.png)

**Figure 2. The Williams Sheep Brain atlas visualised with `brainrender-napari`: with mesh overlays for the brain (grey) and the hippocampus (purple).**

## Why are we adding new atlases?

A fundamental aim of the BrainGlobe project is to make various brain atlases easily accessible by users across the globe. The sheep brain atlas allows for users to use the atlases created by Williams et al easily on BrainGlobe. If you would like to get involved with a similar project, please [get in touch](/contact).
