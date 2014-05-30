There are several projects which have attempted to define standards for tabular information exchange. Some of these may be useful in defining the OMERO.features API, or potentially form a backend storage mechanism.

## Dat
> [dat is an open source tool that enables the sharing of large datasets, the goal being a collaboration flow similar to what git offers for source code.](http://dat-data.com/)

* This is a very recent project started by Max Ogden, [GitHub repo](https://github.com/maxogden/dat)
* [What is dat](https://github.com/maxogden/dat/blob/master/docs/what-is-dat.md)
* `git` for open-data
* Manages data sychronisation and collaborative modifications to data
* Aims to supports billions of rows and real-time access

Some of the GitHub issues look really relevant, such as [common data structure for tabular data](https://github.com/maxogden/dat/issues/16)

## Data
> [data - package manager for datasets](https://github.com/jbenet/data/)

Contains some interesting ideas, could be relevant for sharing data across multiple OMERO servers.

## OPeNDAP
> [OPeNDAP provides software which makes local data accessible to remote locations regardless of local storage format](http://opendap.org/)

* [Quick start guide](http://docs.opendap.org/index.php/QuickStart)
* [The Data Access Protocol — DAP 2.0 (pdf)](http://www.opendap.org/pdf/ESE-RFC-004v1.1.pdf)

## NetCDF
> [NetCDF is a set of software libraries and self-describing, machine-independent data formats that support the creation, access, and sharing of array-oriented scientific data.](http://www.unidata.ucar.edu/software/netcdf/)

* Variables: a multi-dimensional array, has a name, type and shape
* Attributes: has a name, type, length and value (can be an array); can be global (per dataset) or per variable
* Supports user-defined types including compound types

## data.okfn
> [We're creating lightweight standards and tooling to make it effortless to share and get data](http://data.okfn.org/)

An Open Knowledge Foundation project to publish useful datasets in easy to use formats, and attempting to define [simple interchange formats](http://data.okfn.org/doc/data-package)

* [Data Packages](http://dataprotocols.org/data-packages/)
* [Tabular data Packages](http://data.okfn.org/doc/tabular-data-package)
* For example each dataset could consist of a JSON file describing the dataset, a CSV file containing the data, and a JSON file to provide additional metadata for each CSV column

[Key ideas](http://blog.okfn.org/2013/04/24/frictionless-data-making-it-radically-easier-to-get-stuff-done-with-data/) include keeping the format simple so that everyone can use it without rewriting their tools.

## Resource Description Framework
> [RDF is a standard model for data interchange on the Web](http://www.w3.org/RDF/)

Defines the structure of data based on triplets, Subject - Predicate - Object.
* http://en.wikipedia.org/wiki/Resource_Description_Framework
* http://stackoverflow.com/questions/1740341/what-is-the-difference-between-rdf-and-owl
