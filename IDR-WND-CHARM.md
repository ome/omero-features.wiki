# IDR DB WND-CHARM

Preliminary Goal: Blindly create features for everything

## 1. Feature calculation

Run script on compute nodes (multi-cpu, may or may not have shared file system).
* Advantage of a shared FS is multiple compute nodes can work on the same input data without manual chunking between nodes
* [S] Probably using Docker (with access to all CPU/Memory on node)
* Run control scripts

Global variables:
* Choose a uniform square tile size
  - Not all WND-CHARM features are invariant for different scales, resolutions, aspect ratios, etc.

### Control scripts:

Script 1 [S]: Iterate through a set of images:
* Writes a set of single image planes to a folder
* Single C, Z, T, full X-Y plane, plain TIFF format (using Python-Imaging library)
* Image00-C00-Z00-T00.tif

Script 2 [C]: Compute features
* Tell WND-CHARM to use all compute resources to process that folder
* Create TSV indicating to WND-CHARM how each plane should be tiled
  - In future this could also indicate ROIs to be processed instead of planes/tiles
* WND-CHARM reports back when done
* Avoids having to implement a queuing system
* Python script
  - Input folder as parameter
  - Output: Single .sig file per plane per tile
  - Named after input file name + tile indices

Script 3 [S]: Output: ASCII features file
* Script to import features files into OMERO (OMERO.tables), linking to input images
* Initially use the OMERO API for all feature storage and retrieval (HDF5, one per plate/screen, with Image ID and ROI ID)
* Might also have to store tile information (as an ROI?).
  - WND-CHARM decides on the tiling scheme, ROIs for each tile get created as part of post-calculation feature storage in OMERO

Repeat with next set of image planes


## 2. Machine Learning

Machine learning analysis:
* Create feature spaces with target vector (“classes”) defined by metadata


## Milestone 1: end of January
* Script 1 and 2 working for one multi-plane image
  - Input to script 1: Image ID
  - Output from script 2: .sig files for each plane and tile


## General considerations:
* GitHub repo: New OMERO.features branch: https://github.com/ome/omero-features/tree/idr-wnd-charm
* ROIs? In future
* Feature access: Initially all access via OMERO API, people wanting bulk features will have to run an export script pulling the required information out via the API


Next meeting: 28 Jan 2016 1530GMT/1030EST
