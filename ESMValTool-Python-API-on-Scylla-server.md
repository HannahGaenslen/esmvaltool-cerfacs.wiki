ESMValTool 2.8 have been installed on Scylla using the Singularity container (to avoid dependencies issues).
To use the ESMValTool Python API on Scylla one needs to first open a singularity shell:
```
module load tools/singularity
singularity shell -B/data/home/globc -B/data/scratch /data/softs/local/singularity/images/esmvaltool28.sif
Singularity> PATH=/opt/conda/envs/esmvaltool/bin/:$PATH
```
Afterwards it is possible to run a Python script using esmvalcore and esmvaltool functions.