Welcome to the spray-and-pray wiki!

### Help Menu:
usage: spray-and-pray.py [-h] [-fasta FASTA] [-ref REF] [-bam BAM] [-out OUT]
                     [-t T]

************************************************************************

Developed by Arkadiy Garber; University of Montana, Biological Sciences
Please send comments and inquiries to agarber4@asu.edu
************************************************************************

optional arguments:

  -h, --help    show this help message and exit

  -g [file]     Input bin/assembly in FASTA format

  -o [file]     Input ORFs from bin/assembly in FASTA amino acid format

  -ref [file]   Input reference protein database (recommended: nr)

  -bam [file]   Input sorted BAM file with coverage info (optional)

  -out [file]   Name output file

  -t [int]      Number of threads to use for DIAMOND BLAST

### Sample command if providing contigs belonging to a metagenome bin:
`./spray-and-pray -g mybin1.fasta -ref /path/to/nr.faa -bam assemblyCovereage.sorted.bam -out mybin1.summary.csv -t 4`

### Sample command if providing open reading frames belonging to a metagenome bin:
`./spray-and-pray -o mybin1-ORFs.faa -ref /path/to/nr.faa -bam assemblyCovereage.sorted.bam -out mybin1.summary.csv -t 4`

