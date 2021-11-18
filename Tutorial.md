otb utilizes its [directory structure](General-otb-directory-structure) in order to run the workflow. Optionally, you can run some [singularity setup](otb-and-singularity-containers.) before running otb. In general though, your otb run will look like:

### Setup

Clone down the otb directory:

`git clone https://github.com/molikd/otb.git`

**We recommend that you create a /data directory in the top-level otb directory to keep track of input files. These can be soft links. **

There are two types of input you'll need to run otb, a bam file of your HiFi reads, and a left and right fastq/fasta of your Hi-C reads. 

### Running otb 

After cloning otb, and getting your data ready, it is time to start an otb.sh run, it's best to start with finding out what options there are:

```
./otb.sh --help
```

There is the possibility that otb will fail, you can submit a ticket for help, but you can start [starting to troubleshoot](how-to-run-check_env.sh-(Check-Environment)) yourself. It's possible if you are running otb on an older cluster that singularity may give issues, there are some [simple changes](Running-otb-with-unprivileged-user-on-an-older-HPC) you can check. 

You can also create an execution script for otb, you'll use the `-s` flag for a headless run. Here is an example slurm script:

```bash
#!/bin/bash
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -p long
#SBATCH -o "stdout.%j.%N" 		# standard out %j adds job number to outputfile name and %N adds the node
#SBATCH -e "stderr.%j.%N" 		#optional but it prints our standard error
#SBATCH --mail-user=david.molik
#SBATCH --mail-type=START,END,FAIL               #will receive an email when job ends or fails 

module load nextflow/20.07.1

./otb.sh \
	-n "Neodiprion_virginianus_male" \
	-f RawHiC/*_R1.fastq.gz \
	-r RawHiC/*_R2.fastq.gz \
	-b 'RawHiFi/*.bam' \
	-m heterozygous \
	-t 40 \
	--slurm-usda \
	--polish-type simple \
	--busco \
	-l /project/ag100pest/software/OTB_test/busco \
	-p 'insecta_odb10' \
	-c -s
```

### Results

Making sense of your [results](otb-`results`-structure)