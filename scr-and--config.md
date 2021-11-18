In [otb repo](https://github.com/molikd/otb), under the [main directory](General-otb-directory-structure), there are two subirectories, /scr and /config which hold helper functions and configuration for otb. 

In scr there are the following files, you may find youself needing some of the scripts:

<a href="https://github.com/molikd/otb/scr">https://github.com/molikd/otb/scr</a><br>
├── <a href="https://github.com/molikd/otb/scr/check_env.sh">check_env.sh</a> - checks the compute environment, check out [how-to-run](otb-and-singularity-containers.)<br>
├── <a href="https://github.com/molikd/otb/scr/force_prefetch_containers.sh">force_prefetch_containers.sh</a> - forces singularity to grab new underlying containers<br>
├── <a href="https://github.com/molikd/otb/scr/io.sh">io.sh</a> - general functions<br>
└── <a href="https://github.com/molikd/otb/scr/prefetch_containers.sh">prefetch_containers.sh</a> - grabs the required singularity containers, check out [how-to-run](https://github.com/molikd/otb/wiki/how-to-run-check_env.sh-(Check-Environment))<br>


Config holds [nextflow config](https://www.nextflow.io/docs/latest/config.html) files for running otb on different types of clusters:

<a href="https://github.com/molikd/otb/config">https://github.com/molikd/otb/config</a><br> 
├── <a href="https://github.com/molikd/otb/config/none.cfg">none.cfg</a> - for running on local<br> 
├── <a href="https://github.com/molikd/otb/config/sge.cfg">sge.cfg</a> - for running on an sge cluster<br>
├── <a href="https://github.com/molikd/otb/config/slurm_atlas.cfg">slurm_atlas.cfg</a> - for running on USDA's Atlas cluster<br>
├── <a href="https://github.com/molikd/otb/config/slurm.cfg">slurm.cfg</a> - for running on an slurm cluster<br>
└── <a href="https://github.com/molikd/otb/config/slurm_usda.cfg">slurm_usda.cfg</a> - for running on USDA's Ceres cluster<br>

You can request help with new configs in [Issues](https://github.com/molikd/otb/issues). 