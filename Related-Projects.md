There are several projects which have attempted to define standards for tabular information exchange. Some of these may be useful in defining the OMERO.features API, or potentially form a backend storage mechanism.

## NetCDF
> [NetCDF is a set of software libraries and self-describing, machine-independent data formats that support the creation, access, and sharing of array-oriented scientific data.](http://www.unidata.ucar.edu/software/netcdf/)

* Variables: a multi-dimensional array, has a name, type and shape
* Attributes: has a name, type, length and value (can be an array); can be global (per dataset) or per variable
* Supports user-defined types including compound types

## Dat
> [dat is an open source tool that enables the sharing of large datasets, the goal being a collaboration flow similar to what git offers for source code.](http://dat-data.com/)

* This is a very recent project started by Max Ogden, [GitHub repo](https://github.com/maxogden/dat)
* [What is dat](https://github.com/maxogden/dat/blob/master/docs/what-is-dat.md)
* `git` for open-data
* Manages data sychronisation and collaborative modifications to data
* Aims to supports billions of rows and real-time access



