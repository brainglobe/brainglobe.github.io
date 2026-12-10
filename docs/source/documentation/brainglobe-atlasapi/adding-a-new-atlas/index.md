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

    This is a 3D image that represents the anatomy of the brain. 
    
    This can be in your favorite format, as long as you can load it to a numpy array. This data will be the reference
stack, used to represent the anatomy of the brain. 
    If you have more than one reference image (e.g., multiple co-registered transgenic
lines that people can use for registrations), don’t worry: just choose the most important one, and the others can be
distributed via BrainGlobe as well.
3. **An annotation 3D stack**

    This is a 3D volume which annotates voxels in the reference based on brain region. 
    
    The stack must contain 0s in all non-annotated voxels, and integers corresponding to the IDs
of all the different regions. IDs should refer to the finest level of your region hierarchy. For example, in a brain
where the telecephalon has ID 1, the cortex ID 2, and the visual cortex ID 3, a voxel in the visual cortex should be annotated "3". The BrainGlobe Atlas API will take care of pooling all voxels based on their hierarchy information.

    :::{important}
    All region IDs must be non-zero integers, as the ID of 0 is reserved for non-annotated / empty space. 
    :::

4. **A structures hierarchy**

    This is a description of all the structures of the brain and their hierarchy.
    
    You can read this data from your file format of choice (e.g. txt, json or csv), but this data is represented in BrainGlobe with a list of
dictionaries where each dictionary describes a region with the following keys:

    ```python
    STRUCTURE_TEMPLATE = {
    "id": 3,  # region ID as used in the annotation
    "name": "visual cortex",  # full region name
    "acronym": "VIS",  # shortened name of the region
    "structure_id_path": [999, 1, 2, 3],  # path to the structure in the hierarchy, from the root ID up to the current ID
    "rgb_triplet": [255, 255, 255],  # default color for visualizing the region, feel free to leave white or randomize it with a fixed seed
    }
    ```

    The `structure_id_path` is the fundamental key argument for `brainglobe-atlasapi` to understand the hierarchy of your regions.

    :::{important}
    At the very top of the hierarchy should be a "root" structure which contains all the highest-level regions. This must be given the name and acronym "root", but any ID can be used so long as it does not overlap with any other region IDs in the atlas (in this case, 999).
    :::

    Going back to our example above, if telencephalon is 1, cortex 2, and visual cortex 3, `structure_id_path` for the
    cortex region will be \[999, 1, 2], and for the visual cortex region will be \[999, 1, 2, 3]. you don’t necessarily need a fixed
    number of levels in your hierarchy. You should just make sure that there is one and only one root region (i.e., a region
    with `structure_id_path` of length 1). If your atlas does not have a multilevel hierarchy, just create a root region
    that all other regions are children of. How to generate the region hierarchy is up to you; just make sure you have a
    way of generating this list of dictionaries in Python when you start creating the atlas.

### Atlas Metadata

Additionally, there is important metadata that must be specified for each atlas: 
* **ATLAS\_NAME**: the name of the atlas
* **SPECIES**: the scientific name of the species, e.g. “Mus musculus”
* **ATLAS\_LINK**: a link to a website describing the atlas or any other relevant online resource
* **ROOT\_ID**: ID of the root (base) brain region in the hierarchy of brain regions
* **ORIENTATION**: a string specifying the orientation in [this format](https://brainglobe.info/documentation/setting-up/image-definition.html#orientation)
* **RESOLUTION**: resolution of the atlas in micrometers (voxel spacing)
    * For anisotropic atlases, pass a tuple of three values corresponding to the voxel spacing in asr orientation. e.g. an atlas which is 0.5μm in the anterior-posterior and left-right axis but 1.0μm in the superior-inferior axis should pass (0.5, 1.0, 0.5).
* **\_\_version\_\_**: the version number of the atlas, starting from 0 in the first instance, and incrementing on every update / modification
* **ATLAS\_PACKAGER**: contact (name / email) of the person who packaged the atlas in BrainGlobe


## Atlas packaging
Each BrainGlobe atlas is packaged by a dedicated atlas script, written in Python. The main functions of these scripts are to download atlas data and format them to be compatible with BrainGlobe, and to set the metadata of an atlas. This metadata is used to provide information about the atlas (e.g., which species is it about), to give credit to the original creators of the atlas data and to provide data used by other BrainGlobe tools (e.g., the atlas orientation).

Reusable functionality for atlas generation is [available from BrainGlobe](https://github.com/brainglobe/brainglobe-atlasapi/tree/main/brainglobe_atlasapi/atlas_generation/), such as the `construct_meshes_from_annotation` function. To use this functionality in your Python virtual (`conda`) environment, install `brainglobe-atlasapi` with optional dependencies `[dev, atlasgen]`. 

Refer to our [existing packaging scripts](https://github.com/brainglobe/brainglobe-atlasapi/tree/main/atlas_scripts) for more examples of how to structure your very own BrainGlobe atlas packaging script. 

### Retrieving Atlas Data

An important aspect of atlas packaging scripts is that they are reproducible by anyone running the code. This means that the files containing the above data (template, annotations and structures files) should be hosted on a publicly accessible resource on the internet, which does not require a login. Additionally, it is ideal for the hosted atlas files to be openly licensed, for example with the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) attribution. 

We recommend using [pooch](https://pypi.org/project/pooch/) to download files, as it ensures that all files used are up to date. This is done by specifying a hash (SHA-256 by default) for every file downloaded. 