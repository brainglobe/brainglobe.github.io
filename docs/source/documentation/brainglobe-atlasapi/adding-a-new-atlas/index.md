# Adding a new atlas

BrainGlobe uses a standardised way of packaging and representing atlas data, allowing for compatibility across a wide range of software tools. This guide will explain how you can contribute your favourite atlases to the BrainGlobe ecosystem programmatically using Python. 

This guide assumes some familiarity with neuroanatomical atlases. If you need a refresher, refer to the following guide: 

```{toctree}
:maxdepth: 1
what-is-an-atlas
```

## Data needed to contribute an atlas

### Atlas Data

To contribute your favourite atlas in a BrainGlobe-compatible format, these are the fundamental ingredients you’ll
need to have before starting:

1. **A citation**

    A doi link of a published paper / preprint in which the atlas was first described, or a link to an atlas' website. 
2. **A reference / template 3D stack** 

    This is one 3D image (or multiple images!) representing the anatomy of the brain. 
    
3. **An annotation 3D stack**

    This is a 3D volume which annotates voxels in the reference based on brain region ID. 

4. **A structures hierarchy**

    This is a description of all the structures of the brain and their hierarchy.


### Atlas Metadata

Additionally, there is important metadata that must be specified for each atlas: 
* **ATLAS\_NAME**: the name of the atlas
* **SPECIES**: the scientific name of the species, e.g. “Mus musculus”
* **ATLAS\_LINK**: a link to the atlas website or any other relevant source of the data
* **ROOT\_ID**: ID of the root (base) brain region in the hierarchy of brain regions
* **ORIENTATION**: a string specifying the orientation 
* **RESOLUTION**: resolution of the atlas in micrometers (voxel spacing)
* **\_\_version\_\_**: the version number of the atlas, starting from 0 in the first instance, and incrementing on every update / modification
* **ATLAS\_PACKAGER**: contact (name / email) of the person who packaged the atlas in BrainGlobe


## Atlas packaging
Each BrainGlobe atlas is packaged by a dedicated atlas script, written in Python. The main functions of these scripts are to download atlas data and format them to be compatible with BrainGlobe, and to set the metadata of an atlas. This metadata is used to provide information about the atlas, to give credit to the original creators of the atlas data and to provide data used by other BrainGlobe tools (e.g., the atlas orientation).

Reusable functionality for atlas generation is [available from BrainGlobe](https://github.com/brainglobe/brainglobe-atlasapi/tree/main/brainglobe_atlasapi/atlas_generation/), such as the `construct_meshes_from_annotation` function. To use this functionality in your Python virtual (`conda`) environment, install `brainglobe-atlasapi` with optional dependencies `[dev, atlasgen]`. 

Refer to our [existing packaging scripts](https://github.com/brainglobe/brainglobe-atlasapi/tree/main/atlas_scripts) for more examples of how to structure your very own BrainGlobe atlas packaging script. 

### Retrieving Atlas Data

An important aspect of atlas packaging scripts is that they are reproducible by anyone running the code. This means that the files containing the above data (template, annotations and structures files) should be hosted on a publicly accessible resource on the internet, which does not require a login. Additionally, it is ideal for the hosted atlas files to be openly licensed, for example with the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) attribution. 

We recommend using [pooch](https://pypi.org/project/pooch/) to download files, as it ensures that all files used are up to date. This is done by specifying a hash (SHA-256 by default) for every file downloaded. 