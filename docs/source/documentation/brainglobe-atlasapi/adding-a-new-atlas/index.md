# Adding a new atlas

BrainGlobe uses a standardised way of packaging and representing atlas data, allowing for compatibility across a wide range of software tools. This guide will explain how you can contribute your favourite atlases to the BrainGlobe ecosystem programmatically using Python. 

This guide assumes familiarity with neuroanatomical atlases. If you need a refresher, refer to the following guide: 

```{toctree}
:maxdepth: 1
what-is-an-atlas
```

## Data needed to contribute an atlas

To contribute your favourite atlas in a BrainGlobe-compatible format, these are the fundamental ingredients you’ll
need to have before starting:

1. **Information to credit the atlas**

    A publication and / or a website of the atlas, if available.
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

4. **A structures / ontology file**

    This is a description of all the structures of the brain and their hierarchy.
    
    This is represented in BrainGlobe with a list of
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

