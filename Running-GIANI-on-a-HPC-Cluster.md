This is a brief guide to running GIANI on a high performance computing cluster using [Slurm](https://slurm.schedmd.com/overview.html).

An example shell script to submit to a Slurm scheduler for running GIANI on multiple images might looks something like this:

`#!/bin/bash`

`#SBATCH --job-name=giani`

`#SBATCH --cpus-per-task=16`

`#SBATCH --mem=64G`

`#SBATCH --partition=cpu`

`#SBATCH --array=0-9`


`ml Java/1.8`


`srun java -Xmx64G -jar <_Path to GIANI jar file_> <_Path to GIANI job list_> <_Path to GIANI properties file_> $SLURM_ARRAY_TASK_ID`
