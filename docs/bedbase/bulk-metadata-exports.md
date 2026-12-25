# Download everything

One file lists every BED file in BEDbase, with its metadata and a download address:

**<https://data2.bedbase.org/snapshot/latest/bedbase_metadata.tsv.gz>**

It is a gzipped TSV file of about 70 MB, and it is updated on the 1st of each month.
The address never changes. Use it instead of paging through the API.

For example, this finds every ATAC-seq file for the fly genome dm6:

```python
import io, pandas as pd, requests
url = "https://data2.bedbase.org/snapshot/latest/bedbase_metadata.tsv.gz"
beds = pd.read_csv(io.BytesIO(requests.get(url).content), sep="\t", compression="gzip", low_memory=False)
hits = beds[(beds.genome_alias == "dm6") & (beds.assay == "ATAC-seq")]
print(len(hits), "files, for example", hits.bed_url.iloc[0])
```

The same from the command line:

```bash
curl -s https://data2.bedbase.org/snapshot/latest/bedbase_metadata.tsv.gz | gunzip | awk -F'\t' '
  NR==1 {for (i=1; i<=NF; i++) c[$i]=i; next}
  $c["genome_alias"]=="dm6" && $c["assay"]=="ATAC-seq" {print $c["bed_url"]}'
```

## The files

All of them are in `https://data2.bedbase.org/snapshot/latest/`:

| File | Contents |
|---|---|
| `bedbase_metadata.tsv.gz` | One row per BED file: genome, assay, cell type, tissue, target, sample and experiment ids, and more |
| `bedbase_metadata.parquet` | The same table as [Parquet](https://parquet.apache.org/) (65 MB) |
| `bedbase_bedsets.parquet` | One row per BEDset |
| `bedbase_bedset_membership.parquet` | Which BED files are in which BEDset (`bedset_id`, `bedfile_id`) |
| `bedbase_stats.parquet` | One row per BED file: its statistics, and the reference genomes it fits |
| `bedbase_genomes.parquet` | The name and digest of each of those reference genomes |
| `bedbase_embeddings.parquet` | The region2vec embeddings of hg38 files |
| `manifest.json` | When the files were made, and their row counts, sizes and sha256 sums |

The `id` column is the same in every file, so you can join them.

### Metadata

- `bed_url` is the address to download the BED file from. It does not go through the API.
- `genome_alias` is the file's genome, always in lower case.
- Assay names are not uniform: `ChIP-seq` and `ChIP-Seq` both occur. Ignore case when you
  compare them.
- In the TSV file, lists are joined with commas. Tabs, line breaks and double quotes inside a
  value are replaced, by a space or a single quote, so each row is one line.

### Statistics

- GC content, TSS distance and genomic partitions are missing for many files.
- The numbers behind the plots are not included. Get them for one file from
  `GET /v1/bed/{id}/metadata/stats`.
- `tier1_genomes`, `tier2_genomes` and `tier3_genomes` list the reference genomes whose
  chromosomes fit the file, best first. Tier 1 is the best fit. An empty list means that no
  genome is in that tier. If all three are null, the file was not compared, or fits no genome.
  Exact scores are at `GET /v1/bed/{id}/genome-stats`.
- To find the genome of a file, use `genome_alias` in the metadata, not these lists.

### Embeddings

Each `embedding` is a list of numbers, scaled to length 1. The Parquet file's own metadata has
the `model` that made them and their `dimension`. Compare embeddings only if they come from the
same model.

## Dated copies

The files in `latest/` are replaced every month. To cite or repeat a result, use a dated copy,
such as `https://data2.bedbase.org/snapshot/bedbase_metadata_2026_12_01.parquet`. A dated copy
never changes. Copies made before 25 December 2026 have no `bed_url`, TSV,
statistics or embeddings.

This lists them, newest first, with their addresses:

```
GET https://api.bedbase.org/v1/exports
```

So does [bedbase.org/downloads](https://bedbase.org/downloads).
`GET https://api.bedbase.org/v1/objects/exports` lists the same files as GA4GH DRS objects.

We keep the monthly copies for 12 months. After that we keep only those of 1 January, April,
July and October, permanently. For a citation, choose one of these.

## The manifest

`manifest.json` says when the files were made, and lets you check a download. It uses their dated
names:

```json
{
  "schema_version": 1,
  "build_started": "2027-01-01T00:38:11.356975+00:00",
  "build_ended": "2027-01-01T00:54:48.207622+00:00",
  "source_database": "bedbase",
  "files": [
    {"name": "bedbase_metadata_2027_01_01.parquet",
     "file_type": "metadata", "rows": 666318,
     "bytes": 64889345, "sha256": "…"}
  ]
}
```

`rows` is the number of rows actually written to each file (not a separately
queried count), and each `sha256` matches its file on disk, so you can verify a
download end-to-end.

## Querying with DuckDB

[DuckDB](https://duckdb.org/) can search the Parquet files where they are, without downloading
them first:

```sql
SELECT id, name, bed_url
FROM read_parquet('https://data2.bedbase.org/snapshot/latest/bedbase_metadata.parquet')
WHERE lower(assay) = 'chip-seq' AND genome_alias = 'hg38';
```

Join metadata and statistics:

```sql
SELECT m.id, m.name, s.number_of_regions
FROM read_parquet('https://data2.bedbase.org/snapshot/latest/bedbase_metadata.parquet') m
JOIN read_parquet('https://data2.bedbase.org/snapshot/latest/bedbase_stats.parquet') s USING (id)
WHERE m.genome_alias = 'dm6' AND s.number_of_regions > 10000;
```

Find the files that fit a reference genome best:

```sql
SELECT id
FROM read_parquet('https://data2.bedbase.org/snapshot/latest/bedbase_stats.parquet')
WHERE list_contains(tier1_genomes, 'hg38');
```

## How it is produced

On the 1st of each month, a GitHub Action in
[databio/bedbase-loader](https://github.com/databio/bedbase-loader) (`export_metadata.yml`) runs
`bedboss snapshot new`. It reads the tables from PostgreSQL in one transaction, so those files
describe the same moment. The embeddings are read from Qdrant just after, and limited to the same
BED files. If more than 1% of the rows of a file are missing, nothing is published. The dated
files are uploaded first, and then the copies in `latest/`.
