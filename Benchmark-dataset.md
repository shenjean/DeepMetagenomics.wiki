# MarRef 1.6

[MarRef](https://mmp2.sfb.uit.no/marref/) contains 1,271 complete marine genomes with species assignments

## Processing metadata

> Genome metadata `MarRef_1.6.tsv` can be downloaded by clicking on Download -> Contextual TSV

* Get a list of GenBank accession IDs from `MarRef_1.6.tsv`

```
cat MarRef_1.6.tsv| cut -f6 | grep -v assembly_genbank | sed "s/^.*://" | tr -d "?" | cut -d "." -f1 >MarRef.acc
```

* Check if MarRef genomes are present in GTDB training set

```
grep -f MarRef.acc GTDB/sp_clusters_r202.tsv >crosscheck.txt
```

Todo: 
* Download MarRef genome sequences
* Generate labels
* Simulate reads from these 1,271 genomes 