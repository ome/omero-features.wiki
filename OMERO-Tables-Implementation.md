Can OMERO.tables be used as a backend with this API, albeit a limited or inefficient one? Example:

SampleMap:
* ImageID: long:1
* Channel: long:2
* Feature-size: long:130
* Other-key-1: string:fsdfaf

Create a table with columns:
* LongColumn ImageID
* LongColumn Channel
* DoubleArrayColumn[130] Values

Function newFeatureset(dict: TableMetadata, Long: FeatureSize):

1. Create a new HDF5 table
2. Create columns
  * Metadata columns described by TableMetadata
  * DoubleArrayColumn of size FeatureSize
  * Potentially multiple DoubleArrayColumns corresponding to feature-subsets

Function store(dict: SampleMap, list: TableColumns, Double[]: Values):

1. Find a HDF5 file whose metadata columns correspond to TableColumns
2. Create MapAnnotation from SampleMap. Note that SampleMap must include all columns in TableColumns, but may contain extra information that is only stored in the OMERO MapAnnotation, not the HDF5 table
3. Add a row to the HDF5 table with metadata and Values

