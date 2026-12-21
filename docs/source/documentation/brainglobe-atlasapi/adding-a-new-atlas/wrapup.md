# Wrapup function 

* **ATLAS\_NAME**: the name of the atlas
* **SPECIES**: the scientific name of the species, e.g. “Mus musculus”
* **ATLAS\_LINK**: a link to a website describing the atlas or any other relevant online resource
* **ROOT\_ID**: ID of the root (base) brain region in the hierarchy of brain regions
* **ORIENTATION**: a string specifying the orientation in [this format](https://brainglobe.info/documentation/setting-up/image-definition.html#orientation)
* **RESOLUTION**: resolution of the atlas in micrometers (voxel spacing)
    * For anisotropic atlases, pass a tuple of three values corresponding to the voxel spacing in asr orientation. e.g. an atlas which is 0.5μm in the anterior-posterior and left-right axis but 1.0μm in the superior-inferior axis should pass (0.5, 1.0, 0.5).
* **\_\_version\_\_**: the version number of the atlas, starting from 0 in the first instance, and incrementing on every update / modification
* **ATLAS\_PACKAGER**: contact (name / email) of the person who packaged the atlas in BrainGlobe