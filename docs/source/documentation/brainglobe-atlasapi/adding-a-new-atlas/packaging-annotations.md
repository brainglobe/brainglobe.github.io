# Packaging annotations

    The stack must contain 0s in all non-annotated voxels, and integers corresponding to the IDs
of all the different regions. IDs should refer to the finest level of your region hierarchy. For example, in a brain
where the telecephalon has ID 1, the cortex ID 2, and the visual cortex ID 3, a voxel in the visual cortex should be annotated "3". The BrainGlobe Atlas API will take care of pooling all voxels based on their hierarchy information.

    :::{important}
    All region IDs must be non-zero integers, as the ID of 0 is reserved for non-annotated / empty space. 
    :::
