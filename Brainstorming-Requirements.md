A couple of Google Hangouts in late 2013 ([2013-10-30](https://www.openmicroscopy.org/site/community/minutes/minigroup/omero-features-meetings/2013-10-30-omero-features-google-hangout), [2013-11-06](https://www.openmicroscopy.org/site/community/minutes/minigroup/omero-features-meetings/2013-11-06-omero-features-google-hangout)) led to the following initial ideas.

## Brainstorming

Scope
* Feature storage
* Retrieval
* Transfer between systems/applications

What needs to be stored?
* Feature name
* Feature value
* Link to underlying source data, such as
  - Imaging site
  - Image
  - Segmentation
  - ROI
 * Analysis protocol
* Support multiple features per site

Existing standards
* No existing standards for storing features
* Possible starting points:
  - Mahotas
  - Numpy arrays

Protocols and reproducibility. What analysis protocol information should be stored?
* Algorithm identifier
* Parameters
* Transformations of features, such as PCA
* Link to data
* What level of reproducibility?
* What about non-metadata attachments, e.g. classification results?

* Import of features previously calculated outside this framework

Related work
* Mahotas
* OMERO.biobank (Neo4j graph DB)

Possible starting point for storage
* Start with a 2D matrix
* Link to OMERO objects
* ROIs can be used to define complicated regions
* Define a feature-set as a fixed length array of floats
  - Sparsity at the level of featuresets instead of individual features
  - Feature metadata applies to featuresets (e.g. Broad feature-set, WND-CHARM Small feature-set, CMU SLF)
* Row identifier needs to encode complex source data (e.g. features calculated from multiple images, needs ordered IDs)

Possible starting point for retrieval
* Concentrate on bulk retrieval instead of individual features
* Ability to query available feature-sets for a specified list of ROIs
* Generate and return matrix (e.g. HDF5/numpy/whatever)
* Will need a join between OMERO DB and feature storage tables
* Additional metadata (protocols, parameters, etc)
  - In another table that's joined?
  - In a key-value map attached to columns (featuresets)?
  - And similarly for rows (to link feature rows to objects)

Future
* Registry of feature sets

## Implementation practicalities

Potential storage mechanisms
* Postgres
* HDF5 table
* Numpy matrix
* SciDB (R)

Storage structure
* How should storage be structured to maximise I/O?
* Can Featuresets/tables be related to each other?
* How should relationships be described?
* Multiple versions of features
* Separate storage of features values from metadata

Usability
* If a user's query has multiple matches, do we return the latest result or everything?
* If we go with key-value pairs for metadata storage, do we limit the keys/types?

