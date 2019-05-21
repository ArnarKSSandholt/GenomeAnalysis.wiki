## 1. Assembly

The first step of the analysis was to assemble the reads from the PacBio sequencing data provided by the authors of the L. ferriphilum paper.  The tool chosen to perform this analysis was Canu, one of the relatively few assembly programs that support assembling sequences from only PacBio data.  Canu not only assembles the reads into contigs but also performs a quality assessment and trims the reads of any low quality regions before assembling.  For this reason, no thorough quality assessment was run seperately on the reads before Canu was run.

The following command was used to run Canu:

`
    canu
    -p lferriphilum -d lferriphilum-mix
    genomeSize=2.6m 
    -pacbio-raw GenomeAnalysis/GenomeAnalysis/data/DNA_data/ERR2028*.fastq.gz 
    stopOnReadQuality=false 
    maxThreads=4
`

Each of the options mean the following:
 * -p marks the file name prefix of the output files
 * -d marks the name of the directory that the output files will be placed in  
 * The genome size for _L. ferriphilum_ was already known, so it was set with genomeSize as 2.6 million bases.  
 * The stopOnReadQuality flag was set to false since Canu evaluates the quality of the reads to be too low and stops the assembly.  Unfortunately, as there is no other data available, the assembly must be run on despite this.
 * The maxThreads option tells Canu the maximum number of threads it can use.  Each CPU has 2 threads and and 2 CPU's were used for the analysis.

The result of the assembly was a total of 8 contigs, with the largest one being 2577733 bases long.  


## 2. Assembly quality assessment

With the contigs assembled, there was now a need to assess the quality of the assembly and to figure out if more quality control was necessary before continuing with the analysis.  The tool chosen for this assessment was Quast, which stands for Quality Assessment Tool.  It computes a variety of metrics about the assembly but it works best when compared with a reference.  Since assembly from the article was available, it was used as a reference for comparison.  

The following command was used to run Quast:

`
/sw/bioinfo/quast/4.5.4/rackham/bin/quast.py lferriphilum.contigs.fasta -R OBMB01.fasta -t 4
`

Here, only two flags were used.  -R indicates the reference genome while -t indicates the number of threads used.

The result from Quast was that the entire length of the largest contig could be aligned perfectly to the reference but only in two pieces and so it was classified as misassembled.  The other 7 contigs either aligned with portions of the largest contig or didn't align with anything and therefore, they were not used for any further analyses.

The reason for Quast reporting the assembly as a misassembly appears to be that the arbitrary starting point on the circular genome of _L. ferriphilum_ was different in the new assembly compared to the reference.  The alignment can be seen in the dotplot below:

Insert dotplot here!

With that being said, the dotplot also shows that there was a repeat put into the new assembly that was not present in the reference.  


## 3. Annotation

## 4. 

