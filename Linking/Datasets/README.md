# Linking – Datasets of the other groups

This folder contains the RDF datasets produced by the other groups.
They are used in the **Data Interlinking** part of the project to link our GeoNames data
with external data through federated SPARQL queries (`SERVICE`).

## Folder content

| File | Group | Content | Fuseki dataset name |
|------|-------|---------|---------------------|
| G6-musee.ttl | G6  | Museums     | G6-musee |
| G10-commune.ttl | G10 | Communes    | G10-commune |
| G12-monument.ttl | G12 | Monuments   | G12-monument |

## Setup in Apache Jena Fuseki

Each file must be loaded into **its own dataset** in Fuseki.

### 1. Start Fuseki

```bash
./fuseki-server
```

Then open the web interface: <http://localhost:3030>

### 2. Create one dataset per file

For each file of the table above:

1. Go to **Manage → New dataset**.
2. Enter the dataset name given in the column *Fuseki dataset name* (the name must be exactly the same).
3. Choose the type **Persistent** (or *In-memory* for a quick test).
4. Click **Create dataset**.

### 3. Load the data

1. In **Manage**, click **Add data** on the dataset you just created.
2. Click **Select files** and choose the matching file.
3. Click **Upload now**.
