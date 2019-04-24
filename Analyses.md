## 1. Assembly

The first step of the analysis was to assemble the reads from the PacBio sequencing data provided by the authors of the L. ferriphilum paper.  The tool chosen to perform this analysis was Canu, one of the relatively few assembly programs that support assembling sequences from only PacBio data.  Canu not only assembles the reads into contigs but also performs a quality assessment and trims the reads of any low quality regions before assembling.  For this reason, no thorough quality assessment was run on the reads before assembly.

The following command was used to run Canu:

`canu \
 -p lferriphilum -d lferriphilum-mix \
 genomeSize=2.6m \
 -pacbio-raw GenomeAnalysis/GenomeAnalysis/data/DNA_data/ERR2028*.fastq.gz \
 stopOnReadQuality=false \
 maxThreads=4`

