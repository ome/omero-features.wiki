# OMERO.features

The aim of OMERO.features is to design and implement a cross-platform public API for storing and retrieving image features in [OMERO](https://github.com/openmicroscopy/openmicroscopy/). OMERO currently has the ability to store tabular data through [OMERO.tables](http://www.openmicroscopy.org/site/support/omero5/developers/Tables.html), but the addition of several partner projects such as [OMERO.searcher](https://github.com/openmicroscopy/omero_searcher) and [WND-CHRM](https://github.com/wnd-charm/wnd-charm) has revealed some [[limitations|OMERO Tables Limitations]] in the API.

A key requirement of OMERO.features is to support interoperability between OMERO and external applications. Initial discussions led to some [[ideas|Brainstorming Requirements]], and following discussions on the OME development mailing lists we're currently working with [[API Outline]].

## Useful pages
- [[API Outline V1]] is the current minimal API outline
- [[Related Projects]] contains some useful ideas
- [[API Outline]] are the design notes on the long-term plan for OMERO.features.
- [[Related Projects]] is an incomplete list of related or useful projects, feel free to contribute to this page

## IDR work
- [[IDR use cases]]
- [[IDR-WND-CHARM]]
