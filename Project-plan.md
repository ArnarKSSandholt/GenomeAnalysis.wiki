1. DNA Read quality check and preprocessing
   - Since L. ferriphilum was sequenced using the PacBio method, FastQC can’t be used for a quality check.  Fortunately, the Canu assembly software has a built-in quality check so that will be used.
1. Genome assembly
   - With the reads quality checked, the genome can be assembled.  Here, we use Canu for the assembly.  This process is the most time consuming part of the project, likely taking around 12 hours.  The aim is to run it for the first time no later than April 5th.
   - Use Circlator to circularize the genome
1. Assembly quality check
   - To quality check the assembly, we use Quast and/or MUMmerplot.
   - De novo annotation and comparative annotation.  Also use RNAseq data to check annotation
   - Once the assembly is complete and quality checked, we can move on to annotating the genome.  For this, we use Prokka andeggNOGmapper.  
   - This is the last analysis step of the DNA data and it should be done by April 12th.
1. Identify genes of interest for the lifestyle of L. ferriphilum, such as proton pumps (for pH control), metal resistance systems, biofilm formation systems and oxidative stress management.
1. RNA expression analysis.
   - The RNA data comes pre-trimmed but it may still need quality checking with FastQC and Trimmomatic.
   - Once the quality has been assured, the RNA reads need to be assembled into whole transcripts.  This will be done with Trinity.
   - Once assembled, the transcripts must be mapped on to the assembled genome (and possibly other reference genomes) using BWA.
   - With the RNA reads mapped on to the genome, an alignment in a per-position format must be generated with SAMtools.  HTSeq will then be used to count the number of reads on a per-gene basis.  
   - Finally, the DESeq2 package for R will be used to analyse the expression data and test for differential expression.
   - The RNA analysis should be done by April 30th.
1. Interpret the results of the differential expression analysis, try to assess which systems are more active under which condition.
1. Synteny comparison with a closely related species
