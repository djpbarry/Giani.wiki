This is a brief guide to running GIANI on a high performance computing cluster using [Slurm](https://slurm.schedmd.com/overview.html).

An example shell script to submit to a Slurm scheduler for running GIANI on multiple images might looks something like this:

`#!/bin/bash`

`#SBATCH --job-name=giani`

`#SBATCH --cpus-per-task=16`

`#SBATCH --mem=64G`

`#SBATCH --partition=cpu`

`#SBATCH --array=0-9`


`ml Java/1.8`


`srun java -jar <Path to GIANI jar file> <Path to GIANI job list> <Path to GIANI properties file> $SLURM_ARRAY_TASK_ID`

The parameters to pass are as follows:

Path to GIANI jar file: The location on your filesystem of the giani-#.#.#.jar file