The initial API uses flat maps (not nested) to store the column and row metadata. However, within OMERO there is scope for a richer metadata structure, including nested maps and links between OMERO objects. This would be transformed into a flat map for the features API.

## FeatureSet metadata

For example, it might make sense to have an immutable parent object that stores basic information about an algorithm, with invocations of the algorithm creating an inherited object containing the specific parameters used to run the algorithm.

FeatureSetParent
* Name
* Author
* Version

FeatureSet-X
* FeatureSetParent reference
* Parameters


## Sample metadata

The linking of calculated features to the source data has to cope with a large number of types of sources, ranging from individual images or ROIs to combinations of images or ROIs (e.g. when comparing two channels), or derived outputs such as segmentations. Some of this could already be stored in OMERO as individual objects, if the actual features are stored in a file this could be an OriginalFile in the OMERO data repository, or if stored externally a new ExternalDataSource object could be created.
