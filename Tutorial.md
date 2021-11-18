otb utilizes its [directory structure](General-otb-directory-structure) in order to run the workflow. Optionally, you can run some [singularity setup](otb-and-singularity-containers.) before running otb. In general though, your otb run will look like:

### Setup

we recommend that you create a /data directory in the 

### Running otb 

There is the possibility that otb will fail, you can submit a ticket for help, but you can start [starting to troubleshoot](how-to-run-check_env.sh-(Check-Environment)) yourself. It's possible if you are running otb on an older cluster that singularity may give issues, there are some [simple changes](Running-otb-with-unprivileged-user-on-an-older-HPC) you can check. 

### Results

Making sense of your [results](otb-`results`-structure)