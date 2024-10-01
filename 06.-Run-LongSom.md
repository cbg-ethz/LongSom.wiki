
After [installing](https://github.com/cbg-ethz/LongSom/wiki/LongSom-Installation) (**do not forget to activate the conda environment**) and [preparing the input](https://github.com/cbg-ethz/LongSom/wiki/Preparing-input), you are now ready to use LongSom.


LongSom is using [Snakemake](https://snakemake.readthedocs.io/en/stable/index.html) and was designed to run multiple samples in parallel on an HPC. If you are new to snakemake, we recommend visiting [Snakemake's documentation](https://snakemake.readthedocs.io/en/stable/index.html)

### First time

If running LongSom for the first time, you first need to install rule-specific environments.

For this, from the LongSom directory run:
```
snakemake -s workflow/Longsom.smk --use-conda --conda-create-envs-only --configfile config/config.yaml
```

Then, make the bash script to run the workflow `run_LongSom.sh` executable:
```
chmod +x run_LongSom.sh
```
or, if you are using a Slurm Workload Manager: 
```
chmod +x run_LongSom_slurm.sh
```

### Usage (Slurm)

LongSom was originally designed for the Slurm Workload Manager and this is the preferred way to use it. If your HPC does not use SLurm, see below.
If your cluster is using a Slurm Workload Manager, LongSom can simply be run as:
```
./run_LongSom_slurm.sh
```

### Usage (Not Slurm)
If you are using a job scheduler other than Slurm, please visit [Snakemake's plugin catalog](https://snakemake.github.io/snakemake-plugin-catalog/), pick the one corresponding to your system (e.g. [LSF](https://snakemake.github.io/snakemake-plugin-catalog/plugins/executor/lsf.html)), install it and modify the snakemake command in `run_LongSom.sh` accordingly. LongSom's maintainers will likely not be able to help as they do not have access to any other system than Slurm.

Then, LongSom can be run as:

```
./run_LongSom.sh
```
If you are running LongSom locally, just execute the command above, however, this is not supported.
