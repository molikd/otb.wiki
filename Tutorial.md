otb utilizes a nextflow [directory structure](General-otb-directory-structure) in order to run the workflow. Optionally, you can run some [singularity setup](otb-and-singularity-containers.) before running otb. In general though, your otb run will look like:

## Setup

Clone down the otb directory:

`git clone https://github.com/molikd/otb.git`

**Note:** We recommend that you create a /data directory in the top-level otb directory to keep track of input files. These can be soft links.

There are two types of input you'll need to run otb, a bam file of your HiFi reads, and a left and right fastq/fasta of your Hi-C reads. 

If `$NXF_SINGULARITY_CACHEDIR` is set in your .bashrc or more generally in your environment, otb will try to download to that directory. You can prefetch the containers with [prefetch_containers.sh](otb-and-singularity-containers)

## Running otb 

After cloning otb, and getting your data ready, it is time to start an otb.sh run, it's best to start with finding out what options there are:

```
./otb.sh --help
```

When you run otb.sh you will give it a number of command line flags to customize the run, the total flags are as follows:

```
  utilities 
    -h or --help
       display this message and exit

    -v or --version
       display otb version and exit

    -s or --supress
       supress stop and checks, and submit without sending to background

    -c or --check
       perform checks to insure smoother operation

  required:
    -f or --forward
       a fastq or fastq.gz file for the pipline, order does not matter

    -r or --reverse
       another fastq or fastq.gz file for the pipeline, order does not matter

    -in or --reads
       path to reads (generally from pacbio), may include a wildcard for multiple files, can be fastq or bam


  suggested:
    -m or --mode
       mode to use, must be one of "phasing","homozygous","heterozygous","trio", default: homozygous

    -t or --threads
       number of threads to use, clusters sometimes use this as number of cores, default: 20

    -n or --name
       a name for the assembly 

    grid computing:
       select one of the following, defaults to local which is highly not-recomended
    --sge
    --slurm
    --slurm-usda

    --polish-type
       turn on polishing one of:
          "simple": ragtag patching and shhquis rearangement
          "merfin": merfin variant calls ontop of ragtag, bcftools consensus
          "dv": deep variant calls ontop of ragtag, bcftools consensus

    busco:
       busco options, requires a lineage option
    --busco
       busco flag turns on busco
    select one of the following (all imply --busco):
       --auto-lineage
          try to use auto lineage finder from busco
       --auto-lineage-prok
          try to use auto lineage finder from busco, but limit to prokaryotes
       --auto-lineage-euk
          try to use auto linage finder from busco, but limit to eukaryotes
       -l or --lineage
          use a specific lineage with busco (recomended)
       -p or --busco-path
          run busco in offline mode, with path to database, or with database name to try and download
```

The big options are the mode of operation, the type of polishing (if any), and busco options. The mode of operations is denoted by `--mode` or `-m` and is followed by one of:

* `phasing` - phased genomes with Hi-C data
* `homozygous` - for homozygous genomes with Hi-C data
* `heterozygous` - heterozygous genomes with Hi-C data
* `trio` - trio binned genomes with Hi-C data

Polishing can be one of three pipelines, a simple (ragtag.py with error corrected reads), a merfin, or a google deep variant polish, you can also choose not to polish. 

* `simple`: ragtag patching and shhquis rearangement
* `merfin`: merfin variant calls ontop of ragtag, bcftools consensus
* `dv`: deep variant calls ontop of ragtag, bcftools consensus

Busco will try to find existing busco databases if they exist. Busco can be turned on with --busco

in general then your call from otb.sh will look like, you can find this in `/reports/${NAME}.nextflow.command.txt` ([more information on reports dir](otb-`reports`-structure)):

```bash
nextflow run run.nf -c config/slurm_usda.cfg --mode="heterozygous" --threads="40" --readf="RawHiC/JBNL_HiC___CAGTGCTT_Neodiprion_virginianus_I1014_L2_R1.fastq.gz" --readr="RawHiC/JBNL_HiC___CAGTGCTT_Neodiprion_virginianus_I1014_L2_R2.fastq.gz" --busco --polish --polishtype="simple" --readbam='RawHiFi/*.bam' --assembly="Neodiprion_virginianus_male"
```

**note:** that any number of bam files can be used, by denoting the --readbam command with single quotes.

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
	-in 'RawHiFi/*.bam' \
	-m heterozygous \
	-t 40 \
	--slurm-usda \
	--polish-type simple \
	--busco \
	-l /project/ag100pest/software/OTB_test/busco \
	-p 'insecta_odb10' \
	-c -s
```

## Results

Your results will be in /results, and will take the form of:

```
results/
├── busco_no_polish
├── busco_polish
├── filtering
│   ├── bam_check.log.txt
│   ├── fastq_check.log.txt
│   └── filtering_information.log.txt
├── genome
│   ├── left.fastq.gz.stats
│   ├── log
│   │   ├── gfa2fasta.log.txt
│   │   └── HiFiASM.log.txt
│   ├── Neodiprion_virginianus_male.bp.hap1.p_ctg.gfa.fasta 
│   ├── Neodiprion_virginianus_male.bp.hap1.p_ctg.gfa.fasta.stats
│   ├── Neodiprion_virginianus_male.bp.hap2.p_ctg.gfa.fasta
│   ├── Neodiprion_virginianus_male.bp.p_ctg.gfa.fasta 
│   └── right.fastq.gz.stats
├── genomescope
│   ├── genomescope2.log.txt
│   ├── jellyfish.log.txt
│   ├── kcov.txt 
│   ├── Neodiprion_virginianus_male
│   │   ├── fitted_hist.png 
│   │   ├── linear_plot.png 
│   │   ├── log_plot.png 
│   │   ├── lookup_table.txt
│   │   ├── model.txt 
│   │   ├── progress.txt 
│   │   ├── summary.txt 
│   │   ├── transformed_linear_plot.png 
│   │   └── transformed_log_plot.png 
│   └── version.txt 
└── software_versions
    ├── any2fasta_version.txt
    ├── bbtools_version.txt
    ├── bcftools_version.txt
    ├── busco_version.txt
    ├── genomescope_version.txt
    ├── hicstuff_version.txt
    ├── hifiasm_version.txt
    ├── jellyfish_version.txt
    ├── pbadapterfilt_version.txt
    ├── ragtag_version.txt
    ├── samtools_version.txt
    └── shhquis_version.txt
```

Making sense of your [results](otb-`results`-structure)