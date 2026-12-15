# Atlas details

The BrainGlobe atlas API includes a number of atlases in a standardised form that vary based on:
- Species
- Organ
- Developmental stage
- Reference image modality
- Brain region annotations
- Resolution

Sometimes choosing the most appropriate atlas for a specific question is easy (e.g., there is currently only one 
rat atlas in the API). However, in some cases (e.g. adult mouse brains) there are many options. In some cases 
the annotations included with an atlas will dictate the choice — if the brain region you are studying is not included 
in an atlas, it is not much use! In other cases the reference image will be important. If you have imaged your sample 
with lightsheet microscopy (LSFM) it may be useful to use an atlas that also uses this modality. An atlas using a 
different modality (such as serial section two-photon, STP) may produce inferior registration results.

In most software you can choose the atlas from a list, but if using a command line tool, or the API directly, the 
unique key (e.g. `example_mouse_100um` must be used).

Atlases packaged and hosted by other organisations, such as the Allen Institute, are listed separately on the
[External atlases](external-atlases.md) page.

# Available atlases

## Mouse
### [Allen Adult Mouse Brain Atlas](https://doi.org/10.1016/j.cell.2020.04.007)
For many researchers working with mice, this is the "default" atlas for a variety of tasks. It is also the basis for 
the most commonly used common coordinate space (CCFv3). It is usually the best mouse atlas to start with, but it has 
some disadvantages. It has a reference image based on STP, which may not produce the best 
results for other imaging modalities, and you may want to try atlases based on other modalities (see below). It also has 
limited annotations in some regions (alternatives such as the Enhanced and Unified Mouse Brain Atlas may be better 
if the Allen Adult Mouse Brain Atlas is not annotated sufficiently).

Available versions:
* `allen_mouse_10um` - 10μm resolution 
* `allen_mouse_25um` - 25μm resolution
* `allen_mouse_50um` - 50μm resolution
* `allen_mouse_100um` - 100μm resolution

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/allen_mouse.json)


### [Enhanced and Unified Mouse Brain Atlas](https://kimlab.io/brain-map/atlas/) 
This atlas from [Chon et al. (2019)](https://doi.org/10.1038/s41467-019-13057-w) is very similar to the Allen Adult 
Mouse Brain Atlas (it has the same reference image), but it includes additional annotations (e.g. from the 
Franklin-Paxinos atlas). This atlas may be a good choice for those brain regions not annotated sufficiently in the
Allen Adult Mouse Brain Atlas.

Available versions:
* `kim_mouse_10um` - 10μm resolution
* `kim_mouse_25um` - 25μm resolution
* `kim_mouse_50um` - 50μm resolution
* `kim_mouse_100um` - 100μm resolution

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kim_mouse.json)


### [Enhanced and Unified Mouse Brain Atlas v2](https://figshare.com/articles/dataset/Unified_mouse_brain_atlas_v2/25750983) 
The updated version of the Unified Mouse Brain Atlas builds upon 
the work of [Chon et al. (2019)](https://doi.org/10.1038/s41467-019-13057-w), 
which introduced a more finely segmented adult mouse brain atlas with unified anatomical labeling 
based on the Allen Common Coordinate Framework (CCF). The original atlas integrated the Franklin-Paxinos (FP) 
labels into the CCF space, providing consistent and detailed segmentation across brain regions.

Version 2 (2024) contains several key improvements:
* Corrected anatomical labels and updated ontology file to resolve inconsistencies in the original release.
* 20 µm isotropic label volume generated via shape interpolation for high-resolution anatomical accuracy.
* Maintains full compatibility with the original atlas (coordinate space and ontology).

This atlas is only available at 20μm resolution:
* `kim_mouse_isotropic_20um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kim_mouse_isotropic.json)


### [Gubra's LSFM mouse brain atlas](https://doi.org/10.1007/s12021-020-09490-8)
This atlas from [Perens et al. (2020)](https://doi.org/10.1007/s12021-020-09490-8) provides a version of the Allen
Adult Mouse Brain Atlas, based on solvent-cleared brains imaged with LSFM. This atlas may be a 
good choice for registering other similar images. However, please note that this atlas is in a different coordinate 
space to the original Allen atlas (CCFv3). We recommend instead using the second version of this atlas, [Gubra's LSFM 
mouse brain atlas v2](https://brainglobe.info/documentation/brainglobe-atlasapi/usage/atlas-details.html#gubras-lsfm-mouse-brain-atlas-v2).

This atlas is only available at 20μm resolution:
* `perens_lsfm_mouse_20um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/perens_lsfm_mouse.json)


### [Gubra's MRI mouse brain atlas](https://doi.org/10.1007/s12021-023-09623-9)
This atlas is an addition to its LSFM version and provides a version of the Allen
Adult Mouse Brain Atlas, based on T2-weighted MRI. This atlas may be a 
good choice for registering other similar images. However, please note that this atlas is in a different coordinate 
space to the original Allen atlas (CCFv3). In addition this atlas is in flat skull position and so it can be used to 
plan stereotaxic surgeries.

This atlas is only available at 25μm resolution:
* `perens_stereotaxic_mri_mouse_25um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/perens_stereotaxic_mri_mouse.json)


### [Gubra's LSFM mouse brain atlas v2](https://doi.org/10.1007/s12021-023-09623-9)
This atlas is an addition to its MRI version and provides a version of the Allen Adult Mouse Brain Atlas, based on LSFM. 
This atlas may be a good choice for registering other similar images. This atlas is the second version of 
[perens et al. (2020)](https://doi.org/10.1007/s12021-020-09490-8) and was published in 
[perens et al. (2023)](https://doi.org/10.1007/s12021-023-09623-9).  Please note that this atlas is in a different coordinate
space to the original Allen atlas (CCFv3) and to Perens 2020. 


This atlas is only available at 25μm resolution:
* `perens_multimodal_lsfm_25um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/perens_multimodal_lsfm.json)


### [Princeton Mouse Brain Atlas](https://brainmaps.princeton.edu/2020/09/princeton-mouse-brain-atlas-links)
This atlas from [Pisano et al. (2021)](https://doi.org/10.1016/j.celrep.2021.109721) is a version of the Allen
Adult Mouse Brain Atlas with two main differences. Unlike the Allen Adult Mouse Brain Atlas it includes a full 
cerebellum, and the reference image is based on LSFM rather than STP.

This atlas is only available at 20μm resolution:
* `princeton_mouse_20um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/princeton_mouse.json)


### [3D Edge-Aware Refined Atlases Derived from the Allen Developing Mouse Brain Atlases](https://doi.org/10.7554/eLife.61408)
These atlases from [Young et al. (2021)](https://doi.org/10.7554/eLife.61408) are 3D reconstructions of the eight 
developmental stages from the 
[Allen Developing Mouse Brain Atlas](https://developingmouse.brain-map.org/). 
This allows them to be used in automated 3D registration pipelines. 

These atlases vary slightly, as the E11.5, E13.5 and E15.5 atlases contain the complete embryo. The other atlases
(E18.5, P4, P14, P28 and P56) only contain the brain. 

Available versions:
* `admba_3d_e11_5_mouse_16um` - E11.5 at 16μm resolution [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/admba_3d_e11_5_mouse.json)
* `admba_3d_e13_5_mouse_16um` - E13.5 at 16μm resolution [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/admba_3d_e13_5_mouse.json)
* `admba_3d_e15_5_mouse_16um` - E15.5 at 16μm resolution [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/admba_3d_e15_5_mouse.json)
* `admba_3d_e18_5_mouse_16um` - E18.5 at 16μm resolution [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/admba_3d_e18_5_mouse.json)
* `admba_3d_p4_mouse_16.752um` - P4 at 16.752μm resolution [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/admba_3d_p4_mouse.json)
* `admba_3d_p14_mouse_16.752um` - P14 at 16.752μm resolution [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/admba_3d_p14_mouse.json)
* `admba_3d_p28_mouse_16.752um` - P28 at 16.752μm resolution [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/admba_3d_p28_mouse.json)
* `admba_3d_p56_mouse_25um` - P56 at 25μm resolution [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/admba_3d_p56_mouse.json)

### [Kim Lab Developmental CCF v1.0](https://doi.org/10.6084/m9.figshare.26377171.v1) 
A multi-modal atlas of the developing mouse brain. Reference images from LSFM and MRI (adc, dwi, fa, T2) are available at all developmental stages of the atlas (E11.5, E13.5, E15.5, E18.5, P4, P14, P56). Developmental stages E15.5, P04 and P14 additionally also have versions with a MTR MRI reference image.


Available versions:
* at E11.5 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kim_dev_mouse_e11-5.json)
  *  `kim_dev_mouse_e11-5_lsfm_20um` - LSFM template at 20 μm resolution
  *  `kim_dev_mouse_e11-5_mri-adc_31.5um` - MRI adc template at 31.5 μm resolution
  *  `kim_dev_mouse_e11-5_mri-dwi_31.5um` - MRI dwi template at 31.5 μm resolution 
  *  `kim_dev_mouse_e11-5_mri-fa_31.5um` - MRI fa template at 31.5 μm resolution
  *  `kim_dev_mouse_e11-5_mri-t2_31.5um` - MRI T2 template at 31.5 μm resolution
* at E13.5 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kim_dev_mouse_e13-5.json)
  *  `kim_dev_mouse_e13-5_lsfm_20um` - LSFM template at 20 μm resolution
  *  `kim_dev_mouse_e13-5_mri-adc_34um` - MRI adc template at 34 μm resolution
  *  `kim_dev_mouse_e13-5_mri-dwi_34um` - MRI dwi template at 34 μm resolution 
  *  `kim_dev_mouse_e13-5_mri-fa_34um` - MRI fa template at 34 μm resolution
  *  `kim_dev_mouse_e13-5_mri-t2_34um` - MRI T2 template at 34 μm resolution 
* at E15.5 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kim_dev_mouse_e15-5.json)
  *  `kim_dev_mouse_e15-5_lsfm_20um` - LSFM template at 20 μm resolution
  *  `kim_dev_mouse_e15-5_mri-adc_37.5um` - MRI adc template at 37.5 μm resolution
  *  `kim_dev_mouse_e15-5_mri-dwi_37.5um` - MRI dwi template at 37.5 μm resolution 
  *  `kim_dev_mouse_e15-5_mri-fa_37.5um` - MRI fa template at 37.5 μm resolution
  *  `kim_dev_mouse_e15-5_mri-t2_37.5um` - MRI T2 template at 37.5 μm resolution 
  *  `kim_dev_mouse_e15-5_mri-mtr_37.5um` - MRI MTR template at 37.5 μm resolution 
* at E18.5 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kim_dev_mouse_e18-5.json)
  *  `kim_dev_mouse_e18-5_lsfm_20um` - LSFM template at 20 μm resolution
  *  `kim_dev_mouse_e18-5_mri-adc_40um` - MRI adc template at 40 μm resolution
  *  `kim_dev_mouse_e18-5_mri-dwi_40um` - MRI dwi template at 40 μm resolution 
  *  `kim_dev_mouse_e18-5_mri-fa_40um` - MRI fa template at 40 μm resolution
  *  `kim_dev_mouse_e18-5_mri-t2_40um` - MRI T2 template at 40 μm resolution 
* at P04 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kim_dev_mouse_p04.json)
  *  `kim_dev_mouse_p04_lsfm_20um` - LSFM template at 20 μm resolution
  *  `kim_dev_mouse_p04_mri-adc_50um` - MRI adc template at 50 μm resolution
  *  `kim_dev_mouse_p04_mri-dwi_50um` - MRI dwi template at 50 μm resolution 
  *  `kim_dev_mouse_p04_mri-fa_50um` - MRI fa template at 50 μm resolution
  *  `kim_dev_mouse_p04_mri-t2_50um` - MRI T2 template at 50 μm resolution 
  *  `kim_dev_mouse_p04_mri-mtr_50um` - MRI MTR template at 50 μm resolution 
* at P14 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kim_dev_mouse_p14.json)
  *  `kim_dev_mouse_p14_lsfm_20um` - LSFM template at 20 μm resolution
  *  `kim_dev_mouse_p14_mri-adc_50um` - MRI adc template at 50 μm resolution
  *  `kim_dev_mouse_p14_mri-dwi_50um` - MRI dwi template at 50 μm resolution 
  *  `kim_dev_mouse_p14_mri-fa_50um` - MRI fa template at 50 μm resolution
  *  `kim_dev_mouse_p14_mri-t2_50um` - MRI T2 template at 50 μm resolution 
  *  `kim_dev_mouse_p14_mri-mtr_50um` - MRI MTR template at 50 μm resolution 
* at P56 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kim_dev_mouse_p56.json)
  *  `kim_dev_mouse_p56_lsfm_20um` - LSFM template at 20 μm resolution
  *  `kim_dev_mouse_p56_mri-adc_50um` - MRI adc template at 50 μm resolution
  *  `kim_dev_mouse_p56_mri-dwi_50um` - MRI dwi template at 50 μm resolution 
  *  `kim_dev_mouse_p56_mri-fa_50um` - MRI fa template at 50 μm resolution
  *  `kim_dev_mouse_p56_mri-t2_50um` - MRI T2 template at 50 μm resolution 
  *  `kim_dev_mouse_p56_mri-mtr_50um` - MRI MTR template at 50 μm resolution 


### [Kim Lab Developmental CCF v001 (P56)](https://data.mendeley.com/datasets/2svx788ddf/1) 
This atlas is part of a developmental atlas following Luis Puelles' Developmental Vertebrate Ontology. BrainGlobe hosts the original P56 version of this atlas at 10μm resolution with eight different reference 
images - STP, LSFM (iDISCO) and MRI (a0, adc, dwo, fa, MTR, T2). This atlas is now superseded by its 1.0.0 version but continues to be available for reproducibility and archive reasons.

Available versions:
* `kim_dev_mouse_stp_10um` - "normal" CCF serial 2p template at 10μm resolution
* `kim_dev_mouse_idisco_10um` - iDISCO LSFM template at 10μm resolution
* `kim_dev_mouse_mri_a0_10um` - MRI a0 template at 10μm resolution
* `kim_dev_mouse_mri_adc_10um` - MRI ADC (apparent diffusion coefficient) template at 10μm resolution
* `kim_dev_mouse_mri_dwi_10um` - MRI DWI (diffusion-weighted imaging) template at 10μm resolution
* `kim_dev_mouse_mri_fa_10um` - MRI FA (fractional anisotropy) template at 10μm resolution
* `kim_dev_mouse_mri_mtr_10um` - MRI MTR (magnetic transfer ratio) template at 10μm resolution
* `kim_dev_mouse_mri_t2_10um` - MRI T2 template at 10μm resolution

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kim_dev_mouse.json)


### [BlueBrain Barrel Cortex Atlas](https://doi.org/10.1162/imag_a_00209)
This atlas from [Bolaños-Puchet et al. (2024)](https://doi.org/10.1162/imag_a_00209) 
is a version of the Allen Adult Mouse Brain Atlas with the addition of annotations of 33 barrels and barrel columns. 
For more details, please see [the blogpost](/blog/barrel-atlas-added).

Available versions:
* `allen_mouse_bluebrain_barrels_10um` - 10μm resolution
* `allen_mouse_bluebrain_barrels_25um` - 25μm resolution

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/allen_mouse_bluebrain_barrels.json)


### [3D version of the Allen mouse spinal cord atlas](https://doi.org/10.1101/2021.05.06.443008)
This atlas from [Fiederling et al. (2021)](https://doi.org/10.1101/2021.05.06.443008) is a 3D reconstruction of the 
[Allen Spinal Cord Atlas](https://mousespinal.brain-map.org/).

This atlas is only available at a single (20 x 10 x 10μm) resolution:
* `allen_cord_20um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/allen_cord.json)


### [Smoothed version of the Kim et al. mouse reference atlas](https://doi.org/10.1016/j.celrep.2014.12.014)
This atlas is part of the API to support some existing projects. We do not recommend it for any new projects
(use the Allen Adult Mouse Brain Atlas instead).

Available versions:
* `osten_mouse_10um` - 10μm resolution
* `osten_mouse_25um` - 25μm resolution
* `osten_mouse_50um` - 50μm resolution
* `osten_mouse_100um` - 100μm resolution

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/osten_mouse.json)

### [Australian Mouse Brain Atlas](https://imaging.org.au/AMBMC/)
This atlas has a very high resolution (15μm) MRI template. It covers the Hippocampus, Cerebellum, Cortex, 
Basal Ganglia, and Diencephalon. It is quite consistent with the parcellation scheme of the Paxinos and Franklin
mouse brain atlas. At present a drawback of this atlas is that the 
segmentations do not cover the entire brain and is limited to the regions previously mentioned. 
This atlas is only available at 15μm resolution:
* `australian_mouse_15um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/australian_mouse.json)

### [CCFv3 augmented mouse atlas](https://doi.org/10.1162/imag_a_00565)
This atlas is an extended version of the CCFv3, designed to cover the rostral and caudal tips of the mouse brain. 
This atlas is particularly useful for users who require the whole brain to be represented including the posterior 
third of the cerebellum, the brainstem, and the anterior olfactory bulb. It includes two Nissl reference templates, 
one which is a population average from hundreds of mice and one based on three animals. The Nissl template included
in the CCFv3 is slightly misaligned, here the Nissl template has been more precisely registered into the CCFv3 space.
The CCFv3 Augmented also includes new delineations of the granular layer of the cerebellum.

Available versions:
* `ccfv3augmented_mouse_10um` - 10μm resolution
* `ccfv3augmented_mouse_25um` - 25μm resolution

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/ccfv3augmented_mouse.json)

### [DeMBA Developmental Mouse Brain Atlas](https://doi.org/10.1038/s41467-025-63177-9)
This atlas contains 53 days of development including every day from postnatal day 4 to postnatal day 56. Each time point has two atlases, a 20um version with the STPT, and Allen STPT template and a 25um version with the STPT, the Allen STPT, an MRI, and an LSFM template. The Allen STPT template is a transformed version of the default template provided with the Allen CCFv3, it is useful for comparison with the adult CCFv3.  

Available versions:
* at P4 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p4.json)
  * `demba_allen_seg_dev_mouse_p4_20um` 
  * `demba_allen_seg_dev_mouse_p4_25um` 
* at P5 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p5.json)
  * `demba_allen_seg_dev_mouse_p5_20um` 
  * `demba_allen_seg_dev_mouse_p5_25um` 
* at P6 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p6.json)
  * `demba_allen_seg_dev_mouse_p6_20um` 
  * `demba_allen_seg_dev_mouse_p6_25um` 
* at P7 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p7.json)
  * `demba_allen_seg_dev_mouse_p7_20um` 
  * `demba_allen_seg_dev_mouse_p7_25um` 
* at P8 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p8.json)
  * `demba_allen_seg_dev_mouse_p8_20um` 
  * `demba_allen_seg_dev_mouse_p8_25um` 
* at P9 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p9.json)
  * `demba_allen_seg_dev_mouse_p9_20um` 
  * `demba_allen_seg_dev_mouse_p9_25um` 
* at P10 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p10.json)
  * `demba_allen_seg_dev_mouse_p10_20um`
  * `demba_allen_seg_dev_mouse_p10_25um`
* at P11 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p11.json)
  * `demba_allen_seg_dev_mouse_p11_20um`
  * `demba_allen_seg_dev_mouse_p11_25um`
* at P12 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p12.json)
  * `demba_allen_seg_dev_mouse_p12_20um`
  * `demba_allen_seg_dev_mouse_p12_25um`
* at P13 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p13.json)
  * `demba_allen_seg_dev_mouse_p13_20um`
  * `demba_allen_seg_dev_mouse_p13_25um`
* at P14 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p14.json)
  * `demba_allen_seg_dev_mouse_p14_20um`
  * `demba_allen_seg_dev_mouse_p14_25um`
* at P15 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p15.json)
  * `demba_allen_seg_dev_mouse_p15_20um`
  * `demba_allen_seg_dev_mouse_p15_25um`
* at P16 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p16.json)
  * `demba_allen_seg_dev_mouse_p16_20um`
  * `demba_allen_seg_dev_mouse_p16_25um`
* at P17 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p17.json)
  * `demba_allen_seg_dev_mouse_p17_20um`
  * `demba_allen_seg_dev_mouse_p17_25um`
* at P18 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p18.json)
  * `demba_allen_seg_dev_mouse_p18_20um`
  * `demba_allen_seg_dev_mouse_p18_25um`
* at P19 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p19.json)
  * `demba_allen_seg_dev_mouse_p19_20um`
  * `demba_allen_seg_dev_mouse_p19_25um`
* at P20 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p20.json)
  * `demba_allen_seg_dev_mouse_p20_20um`
  * `demba_allen_seg_dev_mouse_p20_25um`
* at P21 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p21.json)
  * `demba_allen_seg_dev_mouse_p21_20um`
  * `demba_allen_seg_dev_mouse_p21_25um`
* at P22 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p22.json)
  * `demba_allen_seg_dev_mouse_p22_20um`
  * `demba_allen_seg_dev_mouse_p22_25um`
* at P23 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p23.json)
  * `demba_allen_seg_dev_mouse_p23_20um`
  * `demba_allen_seg_dev_mouse_p23_25um`
* at P24 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p24.json)
  * `demba_allen_seg_dev_mouse_p24_20um`
  * `demba_allen_seg_dev_mouse_p24_25um`
* at P25 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p25.json)
  * `demba_allen_seg_dev_mouse_p25_20um`
  * `demba_allen_seg_dev_mouse_p25_25um`
* at P26 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p26.json)
  * `demba_allen_seg_dev_mouse_p26_20um`
  * `demba_allen_seg_dev_mouse_p26_25um`
* at P27 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p27.json)
  * `demba_allen_seg_dev_mouse_p27_20um`
  * `demba_allen_seg_dev_mouse_p27_25um`
* at P28 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p28.json)
  * `demba_allen_seg_dev_mouse_p28_20um`
  * `demba_allen_seg_dev_mouse_p28_25um`
* at P29 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p29.json)
  * `demba_allen_seg_dev_mouse_p29_20um`
  * `demba_allen_seg_dev_mouse_p29_25um`
* at P30 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p30.json)
  * `demba_allen_seg_dev_mouse_p30_20um`
  * `demba_allen_seg_dev_mouse_p30_25um`
* at P31 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p31.json)
  * `demba_allen_seg_dev_mouse_p31_20um`
  * `demba_allen_seg_dev_mouse_p31_25um`
* at P32 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p32.json)
  * `demba_allen_seg_dev_mouse_p32_20um`
  * `demba_allen_seg_dev_mouse_p32_25um`
* at P33 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p33.json)
  * `demba_allen_seg_dev_mouse_p33_20um`
  * `demba_allen_seg_dev_mouse_p33_25um`
* at P34 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p34.json)
  * `demba_allen_seg_dev_mouse_p34_20um`
  * `demba_allen_seg_dev_mouse_p34_25um`
* at P35 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p35.json)
  * `demba_allen_seg_dev_mouse_p35_20um`
  * `demba_allen_seg_dev_mouse_p35_25um`
* at P36 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p36.json)
  * `demba_allen_seg_dev_mouse_p36_20um`
  * `demba_allen_seg_dev_mouse_p36_25um`
* at P37 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p37.json)
  * `demba_allen_seg_dev_mouse_p37_20um`
  * `demba_allen_seg_dev_mouse_p37_25um`
* at P38 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p38.json)
  * `demba_allen_seg_dev_mouse_p38_20um`
  * `demba_allen_seg_dev_mouse_p38_25um`
* at P39 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p39.json)
  * `demba_allen_seg_dev_mouse_p39_20um`
  * `demba_allen_seg_dev_mouse_p39_25um`
* at P40 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p40.json)
  * `demba_allen_seg_dev_mouse_p40_20um`
  * `demba_allen_seg_dev_mouse_p40_25um`
* at P41 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p41.json)
  * `demba_allen_seg_dev_mouse_p41_20um`
  * `demba_allen_seg_dev_mouse_p41_25um`
* at P42 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p42.json)
  * `demba_allen_seg_dev_mouse_p42_20um`
  * `demba_allen_seg_dev_mouse_p42_25um`
* at P43 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p43.json)
  * `demba_allen_seg_dev_mouse_p43_20um`
  * `demba_allen_seg_dev_mouse_p43_25um`
* at P44 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p44.json)
  * `demba_allen_seg_dev_mouse_p44_20um`
  * `demba_allen_seg_dev_mouse_p44_25um`
* at P45 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p45.json)
  * `demba_allen_seg_dev_mouse_p45_20um`
  * `demba_allen_seg_dev_mouse_p45_25um`
* at P46 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p46.json)
  * `demba_allen_seg_dev_mouse_p46_20um`
  * `demba_allen_seg_dev_mouse_p46_25um`
* at P47 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p47.json)
  * `demba_allen_seg_dev_mouse_p47_20um`
  * `demba_allen_seg_dev_mouse_p47_25um`
* at P48 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p48.json)
  * `demba_allen_seg_dev_mouse_p48_20um`
  * `demba_allen_seg_dev_mouse_p48_25um`
* at P49 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p49.json)
  * `demba_allen_seg_dev_mouse_p49_20um`
  * `demba_allen_seg_dev_mouse_p49_25um`
* at P50 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p50.json)
  * `demba_allen_seg_dev_mouse_p50_20um`
  * `demba_allen_seg_dev_mouse_p50_25um`
* at P51 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p51.json)
  * `demba_allen_seg_dev_mouse_p51_20um`
  * `demba_allen_seg_dev_mouse_p51_25um`
* at P52 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p52.json)
  * `demba_allen_seg_dev_mouse_p52_20um`
  * `demba_allen_seg_dev_mouse_p52_25um`
* at P53 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p53.json)
  * `demba_allen_seg_dev_mouse_p53_20um`
  * `demba_allen_seg_dev_mouse_p53_25um`
* at P54 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p54.json)
  * `demba_allen_seg_dev_mouse_p54_20um`
  * `demba_allen_seg_dev_mouse_p54_25um`
* at P55 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p55.json)
  * `demba_allen_seg_dev_mouse_p55_20um`
  * `demba_allen_seg_dev_mouse_p55_25um`
* at P56 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/demba_allen_seg_dev_mouse_p56.json)
  * `demba_allen_seg_dev_mouse_p56_20um`
  * `demba_allen_seg_dev_mouse_p56_25um`
### [Dorr MRI Mouse Atlas](https://doi.org/10.1016/j.neuroimage.2008.03.037)
This atlas is a high-resolution, three-dimensional MRI-based atlas of the adult C57Bl/6J mouse brain, providing 
comprehensive anatomical coverage of the cerebrum, cerebellum, and brainstem. The atlas was constructed from 
within-skull, T2-weighted MR images acquired at 32 μm isotropic resolution from forty 12-week-old mice scanned on a 7 T
scanner. Following normalisation, registration, and averaging of individual scans, 62 distinct brain structures were 
manually delineated.

Available versions:
* `dorr_mouse_mri_32um`
  
[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/dorr_mouse_mri.json)
### [Duke Mouse Brain Atlas](https://doi.org/10.1126/sciadv.adq8089)
This atlas from [Mansour et al. (2025)](https://doi.org/10.1126/sciadv.adq8089) is a 15 μm isotropic MRH-based stereotaxic atlas of the adult C57BL/6J mouse brain. The source atlas was built from five 90 ± 2 day male mice scanned in skull, limiting tissue deformation from cranial dissection and conventional histology. Micro-CT images of the skull provide bregma and lambda landmarks in the same stereotaxic space.

BrainGlobe includes the mean diffusivity template as the main reference image, the source annotation image, generated meshes, and 11 additional registered reference images. RCCFv3 is the Duke team's reduced version of the Allen CCFv3 label set, in which related structures smaller than 0.1 mm<sup>3</sup> are grouped into larger regions to reduce registration noise from small structures.

Available versions:
* `duke_mouse_15um` - 15μm resolution
* `duke_mouse_25um` - 25μm resolution
* `duke_mouse_50um` - 50μm resolution
* `duke_mouse_75um` - 75μm resolution
* `duke_mouse_100um` - 100μm resolution
* `duke_mouse_150um` - 150μm resolution
  
[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/duke_mouse.json)


### [CArea Mouse Atlas](https://doi.org/10.64898/2026.01.20.700446)
This atlas has regions which are automatically clustered based on three dimensional maps of gene expression. Voxels 
with similar patterns of gene expression are assigned the same region ID. The template is a population average Nissl 
volume, based on the CCFv3BBP atlas (also in 
[BrainGlobe](https://brainglobe.info/documentation/brainglobe-atlasapi/usage/atlas-details.html#ccfv3-augmented-mouse-atlas)) 
with some improvements. This atlas was constructed from reregistered ISH data from the Allen Institute for Brain Science. 

Available versions:
* `carea_mouse_25um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/carea_mouse.json)


### [Allen CCFv2 Mouse Brain Atlas](https://doi.org/10.1038/nature13186)
This is a mouse brain atlas using version 2 of the commonly used Allen Common Coordinate Framework, which is included 
here for historical reasons. The template is based on 528 Nissl-stained coronal slices from the mouse specimen used in 
the Allen Reference Atlas. This atlas annotates the grey matter and ventricular systems of the mouse brain. This atlas
provides a common coordinate framework for many other useful mouse atlases based on CCFv2. Note that the additional 
reference is an average template based on serial two-photon tomography, and is misaligned with the original Nissl template.

Available versions:
* `ccfv2_mouse_25um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/ccfv2_mouse.json)

### [Allen CCFv2 Mouse Fiber Tracts Atlas](https://doi.org/10.1038/nature13186)
This is a mouse brain fiber tract atlas using version 2 of the commonly used Allen Common Coordinate Framework. Where
the CCFv2 Mouse Brain atlas only provides information on the grey matter and ventricular systems of the mouse brain, 
this atlas contains fiber tract structural annotation information. as delineated in the Allen Reference Atlas. The 
template is based on 528 Nissl-stained coronal slices from the mouse specimen used in the Allen Reference Atlas. 
Note that the additional reference is an average template based on serial two-photon tomography, and is misaligned with 
the original Nissl template.

Available versions:
* `ccfv2_fiber_mouse_25um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/ccfv2_fiber_mouse.json)

### [Allen CCFv2 Developmental Mouse Brain Atlas](https://doi.org/10.1038/nature13186)
This is a developmental mouse brain atlas using version 2 of the commonly used Allen Common Coordinate Framework. 
The template is based on 528 Nissl-stained coronal slices from the mouse specimen used in the Allen Reference Atlas. 
The annotations contain the developmental taxonomy of mouse brain structures as given in the Allen Developing Mouse
Brain atlas. Note that the additional reference is an average template based on serial two-photon tomography, and is 
misaligned with the original Nissl template.

Available versions:
* `ccfv2_dev_mouse_25um`
  
[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/ccfv2_dev_mouse.json)

### [LAMBADA Developmental Mouse Brain Atlas](https://doi.org/10.1016/j.cell.2026.03.013)
This atlas tracks brain development in the mouse at 7 timepoints (P3, P5, P7, P9, P12, P14, P21). Each template is averaged from 20 to 30 LSFM images of iDISCO+ cleared brains of either sex, which were then aligned to an averaged in-vivo MRI scan of three mice per timepoint to correct for any ex-vivo deformation. This is useful for researchers seeking to study the in-vivo volumetric changes of the brain during development. Annotations are based on the CCFv3 Allen annotations. 

Available versions:
* at P3 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/lambada_dev_mouse_p3.json)
  * `lambada_dev_mouse_p3_25um` 
* at P5 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/lambada_dev_mouse_p5.json)
  * `lambada_dev_mouse_p5_25um`
* at P7 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/lambada_dev_mouse_p7.json)
  * `lambada_dev_mouse_p7_25um`
* at P9 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/lambada_dev_mouse_p9.json)
  * `lambada_dev_mouse_p9_25um`  
* at P12 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/lambada_dev_mouse_p12.json)
  * `lambada_dev_mouse_p12_25um` 
* at P14 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/lambada_dev_mouse_p14.json)
  * `lambada_dev_mouse_p14_25um` 
* at P21 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/lambada_dev_mouse_p21.json)
  * `lambada_dev_mouse_p21_25um`
 
### [Allen CCFv1 Mouse Brain Atlas](https://doi.org/10.1038/nature05453)
This is the first edition of the mouse brain atlas in the commonly used Allen Common Coordinate Framework, which is included 
here for historical reasons. The template is based on the 528 Nissl-stained coronal slices from a male P56 mouse brain frozen
in OCT, which was annotated only on the left hemisphere based on the Allen Reference Atlas. This atlas provides a common 
coordinate framework for many other useful mouse atlases and data based on CCFv1. 

Available versions:
* `ccfv1_mouse_25um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/ccfv1_mouse.json)

### [Allen MOmap Mouse Brain Atlas](https://doi.org/10.1016/j.cell.2026.08.046)
This atlas builds on the Allen Adult Mouse Brain Atlas (CCFv3) template and introduces a new parcellation of the motor cortex (MO), based on its diverse subcortical projections and consistent with its cortical connectivity and cell-type composition. The MO is subdivided into 16 modules (MO1–16) of similar size, grouped into a redefined primary motor cortex (MOp; MO1–10) and secondary motor cortex (MOs; MO11–16). Note that these MOp and MOs boundaries differ from those in the standard CCFv3 annotation. The atlas is useful for mapping data onto a finer subdivision of motor cortex than the standard Allen parcellation, while staying compatible with the standard CCFv3 volume.

Available versions:
* `allen_mouse_momap_10um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/allen_mouse_momap.json)

## Rat
### [Waxholm Space atlas of the Sprague Dawley rat brain](https://doi.org/10.1038/s41592-023-02034-3)
The Waxholm Space rat brain atlas features annotations of 222 structures, alongside a 39μm MRI template. It provides detailed delineations 
of the cerebral cortex, hippocampus, striatopallidal areas, midbrain, thalamus, auditory system and fiber tracts.
It is comprehensive, covering the entire rat brain. 
This atlas is only available at 39μm resolution:
* `whs_sd_rat_39um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/whs_sd_rat.json)


### [SIGMA Ex-vivo Rat Brain Atlas](https://doi.org/10.1038/s41467-019-13575-7)
This atlas pairs a population-based Wistar rat (_Rattus norvegicus_) T2*-weighted MRI reference with 222 Waxholm v4 anatomical region labels registered to ex-vivo SIGMA v2 space.
It uses the full-head reference image supplied with the source annotation and includes the Waxholm anatomical hierarchy and meshes for annotated regions and parent structures.

This atlas is available at 90 µm isotropic resolution:

* `sigma_exvivo_rat_90um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/sigma_exvivo_rat.json)

### [SIGMA In-vivo Rat Brain Atlas](https://doi.org/10.1038/s41467-019-13575-7)
This atlas pairs a population-based Wistar rat T2-weighted MRI reference with 222 Waxholm v4 region identities registered to in-vivo SIGMA v2 space.
It includes the anatomical hierarchy, regional and parent meshes, and grey matter, white matter and cerebrospinal fluid probability maps aligned to the MRI reference.

This atlas is available at 150 µm isotropic resolution:

* `sigma_invivo_rat_150um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/sigma_invivo_rat.json)

### [SWC Female Rat Brain Atlas](https://brainglobe.info/blog/swc-female-rat-atlas.html#native-female-rat-atlas)
This atlas is a population-based anatomical template generated from female Lister Hooded rats (5–8 weeks old) using automated serial two-photon tomography. 
It provides a three-dimensional template derived from juvenile female animals, addressing gaps in both resolution and biological diversity in existing rat atlases. 
The atlas is particularly well suited for users who want to work in a native, microscopy-derived female rat brain space. The annotations are curated and adapted from the Waxholm Space rat brain atlas.

This atlas is only available at 50μm resolution:
* `swc_female_rat_50um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/swc_female_rat.json)


### [Waxholm-aligned SWC Female Rat Atlas](https://brainglobe.info/blog/swc-female-rat-atlas.html#waxholm-space-registered-female-rat-atlas)
To support interoperability with existing rat resources, this atlas provides a version of the SWC female rat template registered to Waxholm Space. 
The template is resampled from 50μm to 39μm during registration to Waxholm Space, enabling direct comparison and integration with datasets and tools that already rely on Waxholm Space, while retaining the fine anatomical detail of the SWC template. The annotations are from the Waxholm Space rat brain atlas.

This atlas is only available at 39μm resolution (resampled from 50 µm during registration to Waxholm Space):
* `whs_sd_swc_female_rat_39um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/whs_sd_swc_female_rat.json)

### [Duke Developmental Rat Brain Atlas](https://doi.org/10.1016/j.neuroimage.2013.01.017)
These atlases from [Calabrese et al. (2013)](https://doi.org/10.1016/j.neuroimage.2013.01.017) were obtained from 5 specimens each from 9 different time
points using a 7T MRI. The earliest 5 timepoints were registered to the Ashwell and Paxinos neonatal rat atlas and the last 4 timepoints were registered
to the Paxinos and Watson adult rat atlas to give a consistent view of the structural changes that occur over development. 

These atlases are only available at 25μm resolution:
* `duke_dev_rat_p00_25um` - P0 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/duke_dev_rat_p00.json)
* `duke_dev_rat_p02_25um` - P2 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/duke_dev_rat_p02.json)
* `duke_dev_rat_p04_25um` - P4 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/duke_dev_rat_p04.json)
* `duke_dev_rat_p08_25um` - P8 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/duke_dev_rat_p08.json)
* `duke_dev_rat_p12_25um` - P12 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/duke_dev_rat_p12.json)
* `duke_dev_rat_p18_25um` - P18 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/duke_dev_rat_p18.json)
* `duke_dev_rat_p24_25um` - P24 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/duke_dev_rat_p24.json)
* `duke_dev_rat_p40_25um` - P40 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/duke_dev_rat_p40.json)
* `duke_dev_rat_p80_25um` - P80 [![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/duke_dev_rat_p80.json)

## Other rodent
### [Prairie vole brain atlas](https://doi.org/10.7554/eLife.87029.3.sa0)
This is a brain atlas of the Prairie vole (Microtus ochrogaster) from
[Gustison et al. (2024)](https://doi.org/10.7554/eLife.87029.3.sa0).
This atlas is only available at 25μm resolution:
* `prairie_vole_25um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/prairie_vole.json)

### [African mole-rat brain atlas](https://doi.org/10.64898/2026.10.04.756554)
This is a brain atlas of the African mole-rat (Fukomys anselli) from
[Zhang et al. (2026)](https://doi.org/10.64898/2026.10.04.756554).

This atlas is only available at 20μm resolution:

* `african_molerat_20um`

Its main template was made from LSFM images of 43 hemispheres. Each hemisphere was mirrored to make a full symmetric brain before averaging.

This atlas also has four additional reference images, showing the vasculature of a single individual:

* `african_molerat-vascular-template`
* `african_molerat-vascular_AP-smoothed-template`
* `african_molerat-vascular_DV-smoothed-template`
* `african_molerat-vascular_ML-smoothed-template`

The first additional reference images were also made with LSFM, but the sample has staining for blood vessels. It was registered to the main template's space. The last three are smoothed versions of the first, each with a 1-D Gaussian kernel along a different axis (antero-posterior (AP), dorso-ventral (DV), mediolateral (ML)). They provide suitable registration targets for functional ultrasound imaging (fUSI) data, which is angle-dependent.


[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/african_molerat.json)

## Fish
### [Max Planck zebrafish brain atlas](http://fishatlas.neuro.mpg.de)
This atlas is only available at 1μm resolution:
* `mpin_zfish_1um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/mpin_zfish.json)


### [AZBA: A 3D Adult zebrafish brain atlas](https://doi.org/10.1101/2021.05.04.442625)
This atlas is only available at 4μm resolution:
* `azba_zfish_4um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/azba_zfish.json)


### [Blind Mexican cavefish brain atlas](https://elifesciences.org/articles/80777)
This is a brain atlas of the blind Mexican cavefish (Astyanax mexicanus) from 
[Kozol et al. (2023)](https://elifesciences.org/articles/80777). For more details please
see [the blogpost](/blog/cavefish-atlas-added).
This atlas is only available at 2μm resolution:
* `sju_cavefish_2um`
[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/sju_cavefish.json)


### [Danionella cerebrum Brain Atlas](https://doi.org/10.64898/2026.03.09.710483)
This is a multimodal, mixed-sex reference atlas of the adult _Danionella cerebrum_
brain from [Kadobianskyi et al. (2026)](https://doi.org/10.64898/2026.03.09.710483).
It contains a whole-brain annotation for 276 regions, a two-photon fluoresence reference 
image and an additional confocal reflectance reference image highlighting larger myelinated 
fibre tracts. For more details, see the [blog post](/blog/danionella-atlas-added).

This atlas is only available at 2.5μm resolution:
* `danionella_cerebrum_mixed_2.5um`
[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/danionella_cerebrum_mixed.json)

  
## Lizard
### [Hoops Tawny Dragon Brain Atlas](https://doi.org/10.1007/s00429-021-02282-z)
This is a symmetric atlas of the tawny dragon lizard (Ctenophorus decresii) brain from 
[Hoops et al. (2021)](https://doi.org/10.1007/s00429-021-02282-z) with 224 segmentations, 
made from averaged MRI images of 13 male tawny dragon lizards. 
This atlas is only available at 20μm resolution:
* `hoops_tawny_dragon_20um`
  
[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/hoops_tawny_dragon.json)



## Amphibian
### [UNAM Axolotl Brain Atlas](https://doi.org/10.1038/s41598-021-89357-3)
This is a magnetic resonance imaging based atlas of the Axolotl (Ambystoma mexicanum) from 
[Lazcano et al. (2021)](https://doi.org/10.1038/s41598-021-89357-3). For more details please 
see [the blogpost](/blog/axolotl-atlas-added).

This atlas is only available at 40μm resolution:
* `unam_axolotl_40um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/unam_axolotl.json)


## Human and non-human primate
### [Allen Human Brain Atlas](https://www.brain-map.org)
This atlas is included mostly for visualisation and comparison to the other atlases. 
There are many better atlases (and indeed software tools) for the analysis of human 
neuroimaging data.

This atlas is only available at 500μm resolution:
* `allen_human_500um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/allen_human.json)


### [MRI mouse lemur brain atlas](https://doi.org/10.1016/j.dib.2018.10.067) 
This is an MRI atlas of the grey mouse lemur (Microcebus murinus) from 
[Nadkarni et al. (2018)](https://doi.org/10.1016/j.dib.2018.10.067).

This atlas is only available at 91um resolution
* `nadkarni_mri_mouselemur_91um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/nadkarni_mri_mouselemur.json)

### [Cortical Hierarchy Atlas of the Rhesus Macaque (CHARM)](https://doi.org/10.1016/j.neuroimage.2021.117997)
This is a hierarchical cortical atlas of the rhesus macaque (_Macaca mulatta_) in NIMH Macaque Template (NMT) space
from [Jung et al. (2021)](https://doi.org/10.1016/j.neuroimage.2021.117997).
BrainGlobe packages the finest annotation level and retains the six-level hierarchy, from broad cortical subdivisions
to finer D99-derived cortical regions. Both variants share their anatomical references and coordinate space with
the corresponding ARM atlas, including a skull-stripped reference. For more details please see
[the blogpost](/blog/nmt-macaque-atlases-added).

This atlas is available at 250 µm isotropic resolution in symmetric and asymmetric full-head NMT v2.1 space:
* `nmt_charm_sym_macaque_250um`
* `nmt_charm_asym_macaque_250um`

[View symmetric CHARM in Neuroglancer](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/nmt_charm_sym_macaque.json)
or [view asymmetric CHARM](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/nmt_charm_asym_macaque.json).

### [Subcortical Atlas of the Rhesus Macaque (SARM)](https://doi.org/10.1016/j.neuroimage.2021.117996)
This is a hierarchical subcortical atlas of the rhesus macaque in NMT space from
[Hartig et al. (2021)](https://doi.org/10.1016/j.neuroimage.2021.117996). It was built from high-resolution
ex vivo structural imaging and histological data, then warped and refined in NMT v2 space. The atlas covers
subcortical structures including the basal ganglia, thalamus, hypothalamus, brainstem, and cerebellum.
BrainGlobe packages the finest annotation level and retains the six-level hierarchy. Both variants share their
anatomical references and coordinate space with the corresponding ARM atlas, including a skull-stripped reference.
For more details please see
[the blogpost](/blog/nmt-macaque-atlases-added).

This atlas is available at 250 µm isotropic resolution in symmetric and asymmetric full-head NMT v2.1 space:
* `nmt_sarm_sym_macaque_250um`
* `nmt_sarm_asym_macaque_250um`

[View symmetric SARM in Neuroglancer](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/nmt_sarm_sym_macaque.json)
or [view asymmetric SARM](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/nmt_sarm_asym_macaque.json).

### [Atlas of the Rhesus Macaque (ARM)](https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/nonhuman/macaque_tempatl/template_nmtv2.html)
This atlas combines the cortical CHARM and subcortical SARM resources into a single whole-brain hierarchy,
with a top-level split between cortex and subcortex. It includes a full-head MRI reference and a skull-stripped
additional reference. The atlas is based on [Jung et al. (2021)](https://doi.org/10.1016/j.neuroimage.2021.117997)
and [Hartig et al. (2021)](https://doi.org/10.1016/j.neuroimage.2021.117996). For more details please see
[the blogpost](/blog/nmt-macaque-atlases-added).

This atlas is available at 250 µm isotropic resolution in symmetric and asymmetric full-head NMT v2.1 space:
* `nmt_arm_sym_macaque_250um`
* `nmt_arm_asym_macaque_250um`

[View symmetric ARM in Neuroglancer](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/nmt_arm_sym_macaque.json)
or [view asymmetric ARM](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/nmt_arm_asym_macaque.json).

## Other mammal
### [Cat brain atlas](https://doi.org/10.1002/cne.24271)

This is an MRI atlas of a cat (Felis catus) from [Stolzberg et al. (2017)](https://doi.org/10.1002/cne.24271)

This atlas is only available at 500um resolution:
* `csl_cat_500um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/csl_cat.json)


## Bird
### [Eurasian blackcap atlas](https://doi.org/10.1016/j.cub.2026.03.034)
This is a serial section two-photon atlas of the Eurasian blackcap (Sylvia atricapilla) 
built by the BrainGlobe team ([Sirmpilatze et al. (2026)](https://doi.org/10.1016/j.cub.2026.03.034)). 
For more details please see [the project page](/projects/blackcap/index).

This atlas is only available at 25μm resolution:
* `eurasian_blackcap_25um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/eurasian_blackcap.json)


## Invertebrate

### [Columbia cuttlefish atlas](https://doi.org/10.1016/j.cub.2023.06.007)
This is an MRI atlas of the dwarf cuttlefish (Sepia bandensis) from [Montague et al. (2023)](https://doi.org/10.1016/j.cub.2023.06.007)

This atlas is only available at 50μm resolution:
* `columbia_cuttlefish_50um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/columbia_cuttlefish.json)


### [Kocher Bumblebee Brain Atlas](https://doi.org/10.1016/j.cub.2022.04.066)
This is a confocal microscopy [atlas of the adult bumblebee](https://doi.org/10.1016/j.cub.2022.04.066), made by the Kocher lab.

This atlas has anisotropic resolution (2.542μm in axial direction - along antero-posterior axis - and 1.2407μm in-plane) resolution
* `kocher_bumblebee_2.542um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/kocher_bumblebee.json)


### Drosophila wing disc instar3 atlas.
This is a confocal microscopy atlas of the fruit fly larva's imaginal wing disc, at the 3rd instar developmental stage. It was built by Kaixiang Shuai as part of his MSc thesis, supervised by [Giulia Paci (Mao Lab at UCL)](https://www.tissuemechanicslab.com/gulia) and Alessandro Felder (BrainGlobe team).
This atlas has 2um isotropic resolution. 
* `drosophila_wingdisc_instar3_2um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/drosophila_wingdisc_instar3.json)


### [Virtual Fly Brain JRC2018Unisex neuropils atlas](https://www.virtualflybrain.org/blog/2022/01/01/jrc-2018-templates-rois-jrc2018/)

This atlas packages the JRC2018Unisex adult _Drosophila melanogaster_ brain
template with 46 VFB-painted neuropil ROI annotations. The annotations form a
flat structure list and include source meshes provided by Virtual Fly Brain.

This atlas has anisotropic 0.5189161 × 1.0 × 0.5189161 µm resolution:
* `vfb_jrc2018u_neuropils_fly_0.519um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/vfb_jrc2018u_neuropils_fly.json)

### [Virtual Fly Brain JRC2018Unisex VNC atlas](https://www.virtualflybrain.org/term/adult-vnc-neuropils-court2020-court2020/)

This atlas packages the JRC2018UnisexVNC adult _Drosophila melanogaster_
template with VFB neuropil and domain annotations based on
[Court et al. (2020)](https://doi.org/10.1016/j.neuron.2020.08.005). It has 20
visible non-root regions in a flat structure list and includes source meshes
provided by Virtual Fly Brain.

This atlas has 0.4 µm isotropic resolution:
* `vfb_jrc2018u_vnc_fly_0.4um`

[![View in neuroglancer](https://img.shields.io/badge/Neuroglancer-View%20atlas-blue)](https://neuroglancer-demo.appspot.com/#!https://brainglobe.s3.amazonaws.com/ng_state_files/vfb_jrc2018u_vnc_fly.json)
