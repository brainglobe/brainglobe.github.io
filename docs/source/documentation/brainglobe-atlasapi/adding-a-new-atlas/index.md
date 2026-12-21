# Adding a new atlas

BrainGlobe uses a standardised way of packaging and representing atlas data, following the Allen Institute’s Atlas Asset Organization layout. This allows for compatibility across a wide range of software tools for all of the atlases on our platform. 
In this guide, we will explain how you too can contribute your favourite atlases to the BrainGlobe ecosystem programmatically using Python. 

This guide assumes some familiarity with neuroanatomical atlases. If you need a refresher, refer to the following guide: 

```{toctree}
:maxdepth: 1
what-is-an-atlas
```
TODO: Move this over to another page entirely; this info pertains to all of BG tools, not just packaging!

## Setting things up 
First, follow [these instructions](https://brainglobe.info/community/developers/index.html#setting-up-github-repository-locally) to fork the git repository, and install `brainglobe-atlasapi` with optional dependencies `[dev, atlasgen]` within a developer environment. This will allow you to contribute your own atlas packaging scripts to BrainGlobe. 

If you are new to GitHub, or you have any questions about writing your script, feel free to reach out via a
[GitHub issue](https://github.com/brainglobe/brainglobe-atlasapi/issues) or by contacting us over on [our Zulip channel](https://brainglobe.zulipchat.com/), and we’ll be very happy to provide
you with all the assistance you need to contribute to the project!

## Data needed to contribute an atlas

### Atlas Data

To contribute your favourite atlas in a BrainGlobe-compatible format, these are the fundamental ingredients you’ll
need to have before starting:

1. **A citation**

    A doi link of a published paper / preprint in which the atlas was first described, or a link to an atlas' website. 
2. **A reference / template 3D stack** 

    This is one 3D image (or multiple images!) representing the anatomy of the brain. 
    
3. **An annotation / segmentation 3D stack**

    This is a 3D volume which annotates voxels in the reference based on brain region ID. 

4. **A structures hierarchy / ontology**

    This is a description of all the structures of the brain and their hierarchy.

:::{note}
Many names are interchangeably used to describe the same kinds of data, but for the purposes of clarity we will refer to items 2 to 4 as "reference", "annotation" and "hierarchy" respectively. 
:::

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

In addition to the data listed above, it is possible for an atlas to provide multiple co-registered reference images of multiple modalities (e.g., T1-weighted MRI, Nissl staining, and Light Sheet Fluorescence Microscopy images), multiple annotation sets (e.g., separate mouse brain annotation sets based on the Allen, TMBTA and DSURQE atlases), or multiple resolutions (e.g., a 10μm and a downsampled 50μm version). Guidance for packaging these additional references can be found here: 

```{doc}
multi-format-atlases
```
TODO: Find a way to refer to this file without creating a toctree!

## Atlas packaging
Each BrainGlobe atlas is packaged by a dedicated atlas script, written in Python. The main functions of these scripts are to download atlas data, format them to be compatible with BrainGlobe, and to set the metadata of an atlas all through a final `wrapup_atlas_from_data` function. 

Refer to our [existing packaging scripts](https://github.com/brainglobe/brainglobe-atlasapi/tree/main/atlas_scripts) for more examples of how to structure your very own BrainGlobe atlas packaging script. 

### Retrieving Atlas Data

Your atlas packaging script should download its data from a website hosted on the internet. 

:::{important}
A key aspect of our atlas packaging scripts is that they are reproducible by anyone running the code. This means that the files containing the above data (reference, annotations and structures files) should be hosted on a publicly accessible resource on the internet, which does not require a login. Additionally, it is ideal for the hosted atlas files to be openly licensed, for example with the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) attribution. 
:::

We recommend using [pooch](https://pypi.org/project/pooch/) to download files, as it ensures that all files used are up to date. Any downloaded files should end up in the `~/brainglobe_workingdir/{ATLAS_NAME}/downloads` folder, unless differently specified in the brainglobe-atlasapi configuration.

Once you have your data files and metadata downloaded, you are ready to start packaging your own atlas! 

```{toctree}
:maxdepth: 2
packaging-references
packaging-annotations
packaging-structures
wrapup
multi-format-atlases
```