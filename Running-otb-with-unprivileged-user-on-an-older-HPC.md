Older hpc systems may not have the core underlying dependencies of `otb` installed: singularity and nextflow. There are a few reasons why a user might want to use an older system. Using an older hpc might be an option if usership is lower than a newer alternative, or if the older system is the only system available to the user. 

You can install nextflow and singularity through the use of [miniconda](https://docs.conda.io/en/latest/miniconda.html) the following miniconda recipes are recommended:

* https://anaconda.org/conda-forge/singularity
* https://anaconda.org/bioconda/nextflow

in the singularity.conf (generally in something like .miniconda3/etc/singularity/singularity.conf), you'll have to change the following settings: 

* setuid=no
* enable overlay = no 