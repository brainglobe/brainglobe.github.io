# Packaging structures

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