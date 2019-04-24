## 1. Assembly

The first step of the analysis was to assemble the reads from the PacBio sequencing data provided by the authors of the L. ferriphilum paper.  The tool chosen to perform this analysis was Canu, one of the relatively few assembly programs that support assembling sequences from only PacBio data.  Canu not only assembles the reads into contigs but also performs a quality assessment and trims the reads of any low quality regions before assembling.  For this reason, no thorough quality assessment was run on the reads before assembly.

The following command was used to run Canu:

`
    canu
    -p lferriphilum -d lferriphilum-mix
    genomeSize=2.6m 
    -pacbio-raw GenomeAnalysis/GenomeAnalysis/data/DNA_data/ERR2028*.fastq.gz 
    stopOnReadQuality=false 
    maxThreads=4
`

Here, -p marks the file name prefix of the output files while -d marks the name of the directory that the output files will be placed in.  As the genome size was already known, it was also set with genomeSize as 2.6 million bases.  The stopOnReadQuality flag was set to false since Canu evaluates the quality of the reads to be too low and stops the assembly.  Unfortunately, as there is no other data available, the assembly must be run on despite this.

The result of the assembly was a total of 8 contigs, with the largest one being 2577733 bases long.  


## 2. Assembly quality assessment

## 3. Annotation

## 4. 

