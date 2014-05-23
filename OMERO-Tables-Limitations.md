OMERO.tables is designed for storing tabular data, and currently uses HDF5 for its backend storage. Some of its main limitations are:
* Returned arrays are wrapped as ice objects
* Complex queries aren't supported (for example, it isn't possible to specify a long list of rows to be retrieved in one go)
* Not designed for random access
* Query syntax is defined by Pytables instead of being abstracted away
* Difficult to link rows to other objects

Some of this could be remedied by a client wrapper, for instance to transform the returned results into a user-friendly numpy array or similar. The limitations of querying are less easy to fix.