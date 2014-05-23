## User facing API

As far as user's are concerned features will appear to be stored as 2D tables in which each cell contains a fixed-length array, and rows and columns each have a map of key-value pairs storing the metadata.

```
+---------------+-------------------+-------------------+---+
|               | [FeatureSetMap-1] | [FeatureSetMap-2] |   |
+---------------+-------------------+-------------------+---+
| [SampleMap-1] | [0,1,2,3,4,5,...] |                   |   |
+---------------+-------------------+-------------------+---+
|               |                   |                   |   |
+---------------+-------------------+-------------------+---+


\[FeatureSetMap-1]:
{
  FeatureSet: OME-FeatureSet ABC
  FeatureSetParent: OME-FeatureSet
  Version: 1.0
  Parameter-a: 0.2
  Parameter-b: 'abgh'
  ...
}
\[SampleMap-1\]:
{
  ImageID-1: 123
  ImageID-2: 456
  ...
}
```





