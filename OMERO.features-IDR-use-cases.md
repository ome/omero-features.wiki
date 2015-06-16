# Directly supported use-cases

Initial use-cases, partly motivated by the [IDR project](http://www.lifesci.dundee.ac.uk/news/2015/feb/13/over-%C2%A315-million-jason-swedlow-and-ome-tackle-bioscience-big-data-challenges).

## Query data by predefined columns

OMERO.tables is limited in how many scalar columns it can store, so most features will be stored as an array-column. Only scalar columns can be queried though full rows will be returned. Queriable columns will be called **metadata columns**, and will allow feature rows to be selected by querying the content of these columns. The most obvious use is to select feature rows by ID (e.g. image ID, ROI, ID), by some sort of variable (e.g. treatment condition). If querying by feature value is needed (e.g. selecting by cell area) then unfortunately this feature will have to be stored as a **metadata column**.

## Append metadata columns

Users should be able to take a feature table, and store results into the table, for example a phenotype. This requires the ability to append columns to a table. This isn't currently supported by PyTables, so would have to be implemented by copying the existing table data into a new table (though this could be done transparently by the OMERO.tables API).

## Export and processing features remotely

It'll be impractical to give people write access to the IDR. If features are pre-calculated and stored in the IDR it should be possible to export them from the IDR and import them into a local OMERO.server without needing the original image data. This should currently work since there are no constraints on the contents of table ID columns, i.e. there is no requirement that IDs correspond to actual OMERO object IDs. Optionally the export process could append a URL column containing the OMERO.web URL to the relevant object.

## Local calculation of features to be imported to the IDR

Remote users should be able to pull down image data from the IDR (using the OMERO API), calculate and store features locally, and subsequently submit their feature table for import into the IDR. On the IDR side the table should be validated (e.g. IDs are valid).


# Unsupported use-cases

Use-cases which will be left for users to implement

## Multiscale feature linkage

Users could do this by adding two metadata columns containing the feature-scale, and a grouping ID to provide a link between scales.

## Multi-ROI features

This could include tracks (which requires linking ROIs into a timeseries). In the long-term this could be handled by modifications to the [ROI model](https://github.com/scijava/roi-model). Short term options include storing a list of ROI IDs as a string, either in a table or as an annotation (and storing the annotation ID in the table).
