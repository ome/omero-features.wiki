Can OMERO.tables be used as a backend with the proposed API, albeit a limited or inefficient one?

## Example

Create a table with columns:
* LongColumn ImageID
* LongColumn Channel
* DoubleArrayColumn[130] Values

SampleMap:
* ImageID: long:1
* Channel: long:2
* Feature-size: long:130
* Other-key-1: string:fsdfaf

Extra metadata columns not stored in table:
* Other-key-1: string:fsdfaf

### Function newFeatureset(dict: TableMetadata, Long: FeatureSize, dict: FeatureDict):

1. Create a new HDF5 table
2. Create columns
  * Metadata columns described by TableMetadata
  * DoubleArrayColumn of size FeatureSize
  * Require support for other feature types too, e.g. characters (DNA bases), strings, etc
  * Potentially multiple DoubleArrayColumns corresponding to feature-subsets
3. Create a MapAnnotation on the table containing the feature-set metadata

### Function store(dict: SampleMap, list: TableColumns, Double[]: Values):

1. Find a HDF5 file whose metadata columns correspond to TableColumns
2. Add a row to the HDF5 table with metadata and Values
3. Create MapAnnotation from SampleMap, record offset of inserted row
  * SampleMap must include all columns in TableColumns, but may contain extra information that is only stored in the OMERO MapAnnotation, not the HDF5 table
  * Add two additional fields giving the HDF5 table and an offset to the MapAnnotation. Alternatively the file could be linked using an OriginalFileAnnotation.

### Function fetch(dict: QueryMap):

1. Query all OMERO MapAnnotations by matching the keys-values described in QueryMap
2. For each match lookup the HDF5 file and retrieve the row by offset
3. Return the double-array(s) and metadata columns

Alternatively just ignore all Metadata columns, tables only stores features.

### Building metadata dictionaries

To make things easier for users add some helper methods for constructing the featureset and context dictionaries.
* E.g. `features.cellprofiler.build_featureset_metadata(dict, name, version="1.0", **kwargs)` and append/populate the dict object with the required keys for the cellprofiler featureset, in addition to any other provided keys.
* The required list of keys etc could be found from a feature module-level global method or variable

### Detection of modules
Feature calculation algorithms/modules will need to be registered with OMERO. This could be done in the DB, or perhaps using `omero config append feature.algorithms ...`
