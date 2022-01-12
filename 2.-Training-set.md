# Download data from GTDB

GTDB Data download directory is available at: https://data.gtdb.ecogenomic.org/releases/release202/202.0/auxillary_files/

Files used for training set:

>`sp_clusters_r202.tsv` is the metadata file indicating the representative genome of each GTDB species cluster, the set of 
        genomes assigned to the species cluster, and the average nucleotide identity radius used to 
        circumscribe the species cluster.

> `gtdb_genomes_reps_r202.tar.gz` contains FASTA files for each GTDB representative genome from Release 202

```
wget https://data.gtdb.ecogenomic.org/releases/release202/202.0/auxillary_files/sp_clusters_r202.tsv
wget https://data.gtdb.ecogenomic.org/releases/release202/202.0/genomic_files_reps/gtdb_genomes_reps_r202.tar.gz
```

To do:
* Download `gtdb_genomes_reps_r202.tar.gz`
* Match file names in `gtdb_genomes_reps_r202.tar.gz` to `sp_clusters_r202.tsv`
* Assign labels to each species in `sp_clusters_r202.tsv`


