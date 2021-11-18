In [otb repo](https://github.com/molikd/otb), under the [main directory](General-otb-directory-structure), there are two subirectories, /scr and /config which hold helper functions and configuration for otb. 

In scr there are the following files, you may find youself needing some of the scripts:

<a href="https://github.com/molikd/otb/scr">https://github.com/molikd/otb/scr</a><br>
├── <a href="https://github.com/molikd/otb/scr/check_env.sh">check_env.sh</a><br> - checks the compute environment 
├── <a href="https://github.com/molikd/otb/scr/force_prefetch_containers.sh">force_prefetch_containers.sh</a><br> - forces singularity to grab new underlying containers
├── <a href="https://github.com/molikd/otb/scr/io.sh">io.sh</a><br> - general functions
└── <a href="https://github.com/molikd/otb/scr/prefetch_containers.sh">prefetch_containers.sh</a><br> - grabs the required singularity containers


Config holds [nextflow config](https://www.nextflow.io/docs/latest/config.html) files for running otb on different types of clusters:

<a href="https://github.com/molikd/otb/config">https://github.com/molikd/otb/config</a><br> 
├── <a href="https://github.com/molikd/otb/config/none.cfg">none.cfg</a><br> - for running on local 
├── <a href="https://github.com/molikd/otb/config/sge.cfg">sge.cfg</a><br> - for running on an sge cluster
├── <a href="https://github.com/molikd/otb/config/slurm_atlas.cfg">slurm_atlas.cfg</a><br> - for running on USDA's Atlas cluster
├── <a href="https://github.com/molikd/otb/config/slurm.cfg">slurm.cfg</a><br> - for running on an slurm cluster
└── <a href="https://github.com/molikd/otb/config/slurm_usda.cfg">slurm_usda.cfg</a><br> - for running on USDA's Ceres cluster

You can request help with new configs in Issues. 