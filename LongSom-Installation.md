## Requirements 
- Python 3.X
- [Conda](https://conda.io/projects/conda/en/latest/index.html) 27
- [Singularity](https://sylabs.io/docs/)

### Clone repository
First, download LongSom from github and change to the directory:
```bash
git clone https://github.com/cbg-ethz/LongSom
cd LongSom
```
### Create a conda environment with Snakemake
For more information, visit [Snakemake's installation guide](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html).

```bash
conda install -n base -c conda-forge mamba
mamba create -c conda-forge -c bioconda -n LongSom snakemake #snakemake-executor-plugin-slurm
```

### Activate the environment
```bash
conda activate LongSom
```
This environment should be activated each time you want to use LongSom. If you only want to call SNVs, you're good to go an can

### Install Subread (featurecount)
You can download [Subread](https://sourceforge.net/projects/subread/) and intall it this way:  
```bash
wget https://sourceforge.net/projects/subread/files/subread-2.0.6/subread-2.0.6-source.tar.gz
tar zxvf subread-2.0.6-source.tar.gz
cd subread-2.0.6-source/src/
make -f Makefile.Linux
```

### Install CTAT-LR-fusion
Download the similarity file (simg, 1GB). For more information, please visit [CTAT-LR-fusion's Wiki](https://github.com/TrinityCTAT/CTAT-LR-fusion/wiki#installing-ctat-lr-fusion). 

```bash
cd CTAT_LR_fusion
wget https://data.broadinstitute.org/Trinity/CTAT_SINGULARITY/ctat-LR-fusion/ctat_lr_fusion.v0.13.0.simg
```

### Download genome/transcriptome reference
Note that it is 37GB, and the download + decompression can take some time (1h+ with 10MB/s upload).

```
cd ref
wget https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/GRCh38_gencode_v44_CTAT_lib_Oct292023.plug-n-play.tar.gz
tar zxvf GRCh38_gencode_v44_CTAT_lib_Oct292023.plug-n-play.tar.gz
```

