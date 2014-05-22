# OMERO.features

The aim of OMERO.features is to design and implement a public API in OMERO for storing and retrieving image features in [OMERO](https://github.com/openmicroscopy/openmicroscopy/). OMERO currently has the ability to store tabular data through [OMERO.tables](http://www.openmicroscopy.org/site/support/omero5/developers/Tables.html), but the addition of several partner projects such as OMERO.searcher and WND-CHRM has revealed some limitations in the API.

A key requirement of OMERO.features is to support interoperability between OMERO and external applications. Initial discussions on the ome-development mailing lists have led to some initial technical requirements:




