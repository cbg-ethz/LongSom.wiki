# Input

LongSom takes an aligned `.bam` (containing a `CB` (barcode) tag) file together with a barcodes and cell types annotation `.tsv` file as input. It is designed to run multiple samples in parallel. 

### Input directory
For this, samples need to be organized as:
```{bash}
input_dir
  |-- bam
     |-- SampleID1.bam
     |-- SampleID2.bam
  |-- barcodes
     |-- SampleID1.tsv
     |-- SampleID2.tsv
```
The different SampleIDs will be retrieved from the `input_dir/barcodes` directory, so please be sure to only have the `.tsv` files of the samples you want to analyze there.

### Barcodes
Barcodes files should have an `Index`, containing unique barcodes, and a `Cell_type` column, containing cell type annotation:

```{bash}
Index			Cell_type
AAACCCATCGAGATAA	HGSOC
AAAGTGATCCAACTGA	T.cell
ACACCAAAGGTCCAGA	Fibroblast
ACATGCAGTACGGATG	HGSOC
etc.
```

LongSom compares "cancer" and "non-cancer" cells. For this, you specify which cell types should be viewed as "cancer" in the `config/config.yaml` file. The rest will be viewed as "non-cancer"

# Config



 

