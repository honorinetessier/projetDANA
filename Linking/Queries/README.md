# Queries – Data Interlinking

This folder contains the SPARQL queries used to link our GeoNames data with the datasets of the other groups (see the `Datasets` folder).

## Folder content

| File | Content |
|------|---------|
| `TEST REQUETE` | Step-by-step construction of the queries |
| `FINAL REQUETE` | Final federated query |

## From `GRAPH` to `SERVICE`

We first tried to load the data of the other groups as named graphs and to query them with the `GRAPH` keyword.
In Fuseki this did not work as expected: when loading the files, the data of the other groups was added **directly into the `geoname` graph** instead of into separate named graphs. All the triples were mixed together, so `GRAPH` could not tell our data apart from the data of the other groups.

We therefore switched to the `SERVICE` keyword (federated query): each group's data is loaded into its **own dataset** and queried through its own SPARQL endpoint.



## Running the final query

1. Make sure Fuseki is running and that all the datasets of the other groups have been created and loaded (see the README of the `Datasets` folder).
2. In the Fuseki interface, open the **`geoname`** dataset.
3. Go to the **Query** tab.
4. Paste the content of `FINAL REQUETE` and run it.

