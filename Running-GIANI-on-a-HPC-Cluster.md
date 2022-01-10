This is a brief guide to running GIANI on a high performance computing cluster using [Slurm](https://slurm.schedmd.com/overview.html).

## Example Bash Script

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

### Path to GIANI jar file
The full path to the location on your filesystem of the giani-#.#.#.jar file

### Path to GIANI job list
The full path to a text file containing a list of all the images you wish to analyse with GIANI. The format of this file is very simple and should contain the following:

`0, <Path to Image 1>, 0`

`1, <Path to Image 2>, 0`

`2, <Path to Image 3>, 0`

`3, <Path to Image 4>, 0`

`4, <Path to Image 5>, 0`

`5, <Path to Image 6>, 0`

`6, <Path to Image 7>, 0`

`7, <Path to Image 8>, 0`

`8, <Path to Image 9>, 0`

`9, <Path to Image 10>, 0`

The first column specifies the job number for the Slurm scheduler. The second column lists the images to be analysed. The final column specifies the series within the specified file that is to be analysed.

### Path to GIANI properties file
The location of the XML file containing GIANI properties that are to be used for the analysis.

***

**Go back to [Test Data](https://github.com/djpbarry/Giani/wiki/Test-Data)**

**Proceed to [Scripting with GIANI](https://github.com/djpbarry/Giani/wiki/Scripting-with-GIANI)**