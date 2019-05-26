## 1. Assembly

In order to understand the mechanisms behind the interesting metabolic abilities of _L. ferriphilum_, it's genome needs to be analysed.  The analysis here will start with the same data that Christel et al began with in the paper and attempt to replicate their results.  This means starting with the assembly of the sequenced reads and annotating the genome bot structurally and functionally.  The results can than be interpreted by looking at the known capabilities of _L. ferriphilum_ and attempt to explain them with the results as well as possibly finding unknown capabilities.

The first step of the analysis was to assemble the reads from the PacBio sequencing data provided by the authors of the L. ferriphilum paper.  The tool chosen to perform this analysis was Canu, one of the relatively few assembly programs that support assembling sequences from only PacBio data.  Canu not only assembles the reads into contigs but also performs a quality assessment and trims the reads of any low quality regions before assembling.  For this reason, no thorough quality assessment was run seperately on the reads before Canu was run.

The following command was used to run Canu:

```
    canu
    -p lferriphilum -d lferriphilum-mix
    genomeSize=2.6m 
    -pacbio-raw GenomeAnalysis/GenomeAnalysis/data/DNA_data/ERR2028*.fastq.gz 
    stopOnReadQuality=false 
    maxThreads=4
```

Each of the options mean the following:
 * -p marks the file name prefix of the output files
 * -d marks the name of the directory that the output files will be placed in  
 * The genome size for _L. ferriphilum_ was already known, so it was set with genomeSize as 2.6 million bases.  
 * The stopOnReadQuality flag was set to false since Canu evaluates the quality of the reads to be too low and stops the assembly.  As there is no other data available, the assembly must be run on despite this.
 * The maxThreads option tells Canu the maximum number of threads it can use.  Each CPU has 2 threads and and 2 CPU's were used for the analysis.

The quality checks that Canu runs on the data show that most of the sequenced reads, around 95% of them, are of too low quality and must be thrown out.  However, this is only ~2% of the bases that the entire set of reads covers, so this is likely not an issue.  Most of the remaining read then had to be trimmed to some extent but this is also to be expected given the likely presence of primers and possibly contaminants in the data.  This does show, however, that quality control steps are vital before going ahead with the assembly.

The result of the assembly was a total of 8 contigs, with the largest one being 2577733 bases long.  This is a bit longer than the sequence used by Christel et al in the article, their sequence was 2569357 bases long.  This was then assessed in the next step of the analysis.


## 2. Assembly quality assessment

With the contigs assembled, there was now a need to assess the quality of the assembly and to figure out if more quality control was necessary before continuing with the analysis.  The tool chosen for this assessment was Quast, which stands for Quality Assessment Tool.  It computes a variety of metrics about the assembly but it works best when compared with a reference.  Since assembly from the article was available, it was used as a reference for comparison.  

The following command was used to run Quast:

```
quast.py lferriphilum.contigs.fasta -R OBMB01.fasta -t 4
```

Here, only two flags were used.  -R indicates the reference genome while -t indicates the number of threads used.

The result from Quast was that the entire length of the largest contig could be aligned perfectly to the reference but only in two pieces and so it was classified as misassembled.  The other 7 contigs either aligned with portions of the largest contig or didn't align with anything and therefore, they were not used for any further analyses.

The reason for Quast reporting the assembly as a misassembly appears to be that the arbitrary starting point on the circular genome of _L. ferriphilum_ was different in the new assembly compared to the reference.  The alignment can be seen in the dotplot below, generated using Gepard:

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/quality_assessment/gepard_dotplots/dotplot_1contig_lferrart.jpeg)

**_Image 1._** _A dotplot comparing the largest contig from the Canu assembly of the _L. ferriphilum_ genome and the assembled genome from the article by Christel et al.  Notice the repeats at the start and end of the sequence, an inverted one at the start and a normal one at either the start or the end._

While it is clear that the new assembly aligns with the old, there is one issue here:  There is an inverted repeat present at the start of the assembly and a normal repeat at either the start or end of the assembly, effectively an overlap.  If you look closely, the same can be seen in the reference genome. For a clearer picture of the repeats, see the dotplot below:

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/quality_assessment/gepard_dotplots/dotplot_1contigx2_nocut.jpeg)

**_Image 2._** _A dotplot comparing the largest contig from the assembly to itself.  The repeats are very obvious here._

These repeats are fairly long, ~20000 bp.  That means that several genes are likely to be found on them and this could cause issues for later stages of the analysis, especially RNA mapping due to single reads mapping to many locations.  Therefore, it is important to get rid of these.  To find the exact location of the repeats, the NUCmer function of MUMmer was used.  Then, Samtools was used to cut off the right parts of the sequence.  See the commands below and the final dotplot:

```
nucmer -maxmatch -nosimplify lferr_genome.fasta lferr_genome.fasta

show-coords -lrcTH out.delta > overlap_coord.out

samtools faidx lferr_genome.fasta tig00000001:1-2546901 > lferr_genome_final.fasta
```

_**Table 1.**  The relevant parts of the table that NUCmer outputs.  The sequence maps to itself, both as an inverted repeat at the start and as a repeat at the start and end._

| Start 1 | End 1 | Start 2 | End 2 | Length of match 1 | Length of match 2| Percentage match |
|-------------|-----------|-------------|-----------|-----------------------|----------------------|------------------|
|1 | 24038 | 24038 | 1 | 24038 | 24038 | 99.25 |
|1 | 11992 | 2570922 | 2558892 | 11992 | 12031 |  99.50 |
|12034 | 30855 | 2558892 | 2577733 | 18822 | 18842 | 99.78 |

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/quality_assessment/gepard_dotplots/dotplot_final.jpeg)

_**Image 3.** A dotplot of the edited contig against itself.  The large repeats are no longer present though there are still smaller repeats along the sequence._

From the dotplot, it is clear that the repeats at the start and end are gone.  However, a fairly large repeat still remains in the sequence though this one is in the middle and is hard to get rid of.  It may also be biologically relevant and therefore will remain.  The length of the edited contig is 2546901 bases, a bit shorter than the 2569357 base long contig used in the paper.  That one still has a large repeat remaining at the beginning and end of the seuqence which may expain this result.  Running Quast on the edited result did not change the the it much.  Quast still considers it a misassembly due to the mismatch in starting locations and the sequences still align perfectly with the reference.  However, the quality of the sequence should be better after the editing and it should help in mapping RNA reads later in the analysis.

## 3. Annotation

In this project, we are interested in understanding the mechanisms that allow _L. ferriphilum_ to survive and thrive in the extreme environment that it is found in as well as those behind it's ability to metabolize iron and other metals.  To accomplish this, we want to annotate the genome of _L. ferriphilum_ both structurally and functionally.  This means that we must not only locate both protein coding and RNA coding genes but we must also find the function of the product they can be translated into.  Both of these goals can be achieved using Prokka, a type of annotation software.  The command used to run it is below:

```
prokka --prefix lferr --force --addgenes --genus Leptospirillum --species ferriphilum --strain DSM_14647 
--gram neg --usegenus --proteins Leptospirillum --cpus 0 --rfam lferr_genome_final.fasta
```

The flags for the command mean the following:
 * --prefix simply gives the prefix for the names of the output files
 * --force deletes any files already present in the output directory
 * --addgenes adds a gene feature for every CDS feature, identifying the gene name where possible
 * --genus tells Prokka what genus the organism being annotated has
 * --species tells Prokka the species name
 * --strain tells Prokka the strain name
 * --gram either pos or neg indicates if the species is Gram-positive or -negative
 * --usegenus tells Prokka to use genus specific databases if available
 * --proteins fasta file of trusted proteins to first annotate from.  Here used identified proteins from other species of _L. ferriphilum_
 * --cpus give the number of CPU's to use.  0 for as many as are available
 * --rfam tells Prokka to also search for ncRNA's+

The output from running Prokka was a folder with files of various formats with information on identified genes and their products.  Prokka identified a total of 2588 genes of which 577 were labeled hypothetical proteins, meaning the sequence resembles a protein coding sequence but no function could be identified.  These results are fairly good, even comparing with the annotation from the article where 2541 genes were identified of which 646 were labeled as hypothetical proteins.  The reason for the difference in the number of genes identified is likely that different settings were used for Prokka, perhaps Christel et al did not search for ncRNA's as well.

In order to ensure that the annotation provided by Prokka was accurate, a different annotation software, called EggNOG-mapper, was applied on the genome.  EggNOG does not identify genes in a sequence, rather it takes in a fasta file with identified genes and tries to assign functional annotation to them.  EggNOG was used as an online tool rather than running it locally and it is available at [http://eggnog-mapper.embl.de/](http://eggnog-mapper.embl.de/).  

Finally, for later analyses it was necessary to map the new annotation to the annotation carried out by Christel et al but this information can also help in finding the correct function of all the proteins.  To accomplish this, the BLAST+ command line application was used to compare every gene found in the new annotation with each gene from the annotation by Christel et al creating a list of corresponding genes.  This list was then merged with the information from the EggNOG-mapper annotation so that the annotations could be easily compared.

When looking at the annotations list, the results vary greatly between genes.  For most of them, the new annotation agrees with the old one and the EggNOG annotation also agrees in many cases.  However, there are cases where none of them agree with each other and a fairly large number of cases where the EggNOG annotation doesn't agree with the other two.  See the table below for a few examples.

_**Table 2.**  A few example of annotations from Prokka, the article (also Prokka) and EggNOG.  The full table has some more information such as KEGG IDs._

| Prokka ID | Prokka annotation | Article ID | Article annotation | EggNOG annotation |
|-------------|-----------|-------------|-----------|--------|
| BDKBJLID_00005 | chloride channel protein | EriC | LFTS_01722 | chloride channel protein, CIC family | chloride channel |
| BDKBJLID_00079 | putative IstB-like ATP-binding protein | LFTS_01792 | hypothetical protein | ISPsy14, transposition helper protein |
| BDKBJLID_02258 | phosphoglucomutase, alpha-D-glucose phosphate-specific | LFTS_01394 | phosphoglucomutase | Phosphoglucomutase/phosphomannomutase, C-terminal domain |

You can also look at the full table [here](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/annotation_comparison/fasta_merge.csv).  

The genes that are most interesting here are ones that are connected to the special properties of _L. ferriphilum_, mainly the metabolic pathways related to metal resistance, low pH resistance, nitrogen and carbon dioxide fixation, creation of a biofilm, motility and other factors.  This specific information can be found in tables S1 to S8, where the annotation information is available for the specific genes Christel et al put into each functional category.  These tables were extracted and the genes from the new annotation were paired with their counterparts using the information in the annotation table.  This information could then be used in later analyses.

Finally, the KEGG IDs that EggNOG gives can be used to highlight reactions that occur in _L. ferriphilum_ on KEGG's pathway maps.  This is mostly for interpretation of the data and as such is left to the discussion section.

!!!Think about whether the metabolic pathway stuff should be here!!!

## 4. Synteny comparison

A good way of seeing how an organism has evolved differently from a relative is to do a synteny comparison of their genomes.  Here, we will look at a synteny of _L. ferriphilum_ and _Leptospirillum ferrooxidans_, a different species of the same genus which also has a fully sequenced genome.  Satsuma2 was used to do the synteny, producing files with the coordinates of corresponding portions of the two genomes.  This was then fed into MizBee, a visualization software, resulting in the graph below.

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/synteny/mizbee_synteny.png)

_**Image 4.**  The MizBee synteny graph._

Another type of visualization can be achieved with Artemis, a genome viewer.  By first using BLAST to compare the two genomes and then having Artemis visualize it with both genomes and the comparison file we get the following image:

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/synteny/artemis_synteny.png)

_**Image 5.**  The Artemis synteny graph._

Neither of these images is very easy to interpret but it is very clear that a fair bit of shuffling has occurred since these two species split.  It also seems that large chunks of the genome have been inverted (the red lines on picture from Artemis) while other, smaller parts don't map at all.  All in all, this is what one would expect from a synteny of two closely related species.  

## 5. RNA read quality assessment

With the analysis of the genome we have obtained more information on the systems present in _L. ferriphilum_.  However, this information doesn't tell us anything about how exactly these systems are utilized during growth.  In order to understand this, Christel et al set up a growth experiment with cultures grown in a countinous-culture where the electron donor was ferrous iron (Fe<sup>2+</sup>), which _L. ferriphilum_ can oxidize to ferric iron (Fe<sup>3+</sup>), and cultures grown in flasks where the only source of energy was chalcopyrite (CuFeS<sub>2</sub>), a substance _L. ferriphilum_ is known to be able to break down.  A differential expression analysis on these two growth conditions should help to elucidate which genes are important for survival and growth in each condition.  For more information on the specifics of the growth medium, see the [article](https://aem.asm.org/content/84/3/e02091-17#sec-16).  The reads are short reads sequenced using Illumina technology.

The first step of the differential expression analysis is quality checking and trimming the raw RNA reads provided by Christel et al [here](https://fairdomhub.org/investigations/162/snapshots/1).  Trimming was done using Trimmomatic whereas FastQC was used for quality checking.  The trimmed reads were provided and so Trimmomatic was not run during this analysis but the results below show the difference between the read before and after trimming.

If Trimmomatic had been run, the command would have been something along these lines:

```
java -jar trimmomatic-0.35.jar PE -phred33 ERR2036629_1.fastq.gz ERR2036629_2.fastq.gz ERR2036629_P1.trim.fastq.gz ERR2036629_S1.trim.fastq.gz ERR2036629_P2.trim.fastq.gz ERR2036629_S2.trim.fastq.gz ADAPTER_TYPE LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```

This would trim away adapters and leading and trailing bases below a Phred score of 3 (this threshold would probably be set considerably higher, around 28).  It would also trim if it found any set of 4 bases with a Phred score below 15 (this threshold would also be set closer to 28) and throw away any reads with a length under 36 after trimming.  This would then have to be run for all 10 RNA sequencing runs.

The trimmed and untrimmed reads were run through FastQC with the following command:

```
fastqc -o fastqc_output -f fastq -t 4 data/RNA_noTrim/* data/RNA_Trim/*
```

The output was then collated using MultiQC, a very useful application that allows you to view the output of several quality checking reports in single graphs.  Below, we can see the results from a few of the most important graphs: The sequence suality histogram, showing the average phred score of each base in every read, the adapter content, showing how large a portion of each read was found to be from adapters, and the per sequence GC content, showing the average GC content of reads from each file.  For this analysis, only the paired-end trimmed files were considered as those are the ones that would be used for further analysis.

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/quality_assessment/fastqc_output/seq_quality_notrim.png)

_**Image 6.**  Graph showing the average phred quality score for each position in the reads from each file containing untrimmed reads.  For most of the files, the score is fairly good but several also fall below the threshold of phred score of 28 and need to be improved._

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/quality_assessment/fastqc_output/seq_quality_trim.png)

_**Image 7.**  Graph showing the average phred quality score for each position in the reads from each file containing trimmed paired-end reads._

These two images show the average phred score, a quality metric, for each base in each read for every file read into FastQC.  The first image shows the read before trimming and the second after trimming.   The quality appears to have been considerably improved, ensuring that no position in any file falls below the cutoff phred score of 28.  

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/quality_assessment/fastqc_output/seq_adapter_content_notrim.png)

_**Image 8.**  Graph showing the adapter content for the untrimmed files.  Clearly, there is a significant amount of adapters present that need to be trimmed away._

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/quality_assessment/fastqc_output/seq_adapter_content_trim.png)

_**Image 9.**  Graph showing the adapter content for the trimmed files.  With the trimming, the adapters have been almost completely removed._

The images above show that there was a fair amount of adapters present in the raw read that needed to be removed.  Trimmomatic almost completely removed them, considerably improving the quality of the reads.  It does seem that there is some small amount still present but it shouldn't affect the analysis too heavily.

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/quality_assessment/fastqc_output/seq_GC_content_notrim.png)

_**Image 10.**  Graph showing the average GC content for in each file of untrimmed reads._  

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/quality_assessment/fastqc_output/seq_GC_content_trim.png)

_**Image 11.**  Graph showing the average GC content for in each file of trimmed reads._ 

The final set of images show the GC content and how it varies in each file.  The expected result is a normal curve, something that a few of the files get close to but others are quite distant from.  This parameter wasn't really improved by the trimming, which does make sense as the largest part of each file had an acceptable quality of read and the parts that were trimmed shouldn't be too biased in either direction.  Therefore, this speaks more of the general quality of the experiment, something that can't be improved with trimming.

While the GC content points to some potential issues with the data, the trimmed reads still fulfill the minimum criteria for continuing with the analysis: The quality of the reads is acceptable and any adapters have been trimmed away.  The next step, then, is mapping and counting.

## 6. RNA mapping and counting

With the reads being of acceptable quality, the next step of the analysis is to map the read to the genome and then count the number of hits on each gene.  There are several options for mapping software but the one used here is the Burrows Wheeler Alignment Tool or BWA.  This tool is made for mapping low-divergence sequences against a large reference genome.  It consists of three algorithms with different use cases but the one used here is BWA-MEM, which is specialized for sequences 70bp to 1Mbp in length.  It is generally faster and more accurate than the others and especially better with shorter sequence Illumina reads such as those used here.

As BWA produces output in large SAM or BAM files, the whole process of mapping and counting was piped together.  Once the reads were mapped, they had to be sorted using Samtools, software that is used to manipulate genomic data in SAM or BAM format.  The output from Samtools was then piped into HTSeq, software that is used to count reads that map to genomic features.  This would then output a file with counts for each gene for each condition and replicate.  There were 10 samples with three from the bioreactor, two from the bioleaching experiment and a technical replicate for each.  Before that, however, BWA required that a reference database be created with the following command:

```
bwa index -p genome_ref_db.fasta lferr.fna
```

Here, -p simply gives the name of the database to be created.  In this case, the database is simply the assembled _L. ferriphilum_ genome contained in the file lferr.fna.  With that done, each of the trimmed RNA read files had to be run through the pipeline separately.  Here is a sample command:

```
bwa mem -t 8 genome_ref_db.fasta data/RNA_Trim/ERR2036629_P1.trim.fastq.gz data/RNA_Trim/ERR2036629_P2.trim.fastq.gz  | 
samtools sort | 
htseq-count -t CDS -i ID -f bam -s no -r pos - lferr_no_genome.gff > output_2036629.txt

```

The flags mean the following:
 * -t on the bwa mem tells BWA how many threads it can use
 * -t on htseq-count tells HTSeq to count sequences that map to features marked as a CDS
 * -i tells HTSeq the format of the identity identifier
 * -f gives the input file format
 * -s no tells it to consider reads that map on the either strand, not just the correct one
 * -r pos tells HTSeq to expect a BAM file sorted by position

This resulted in 10 files that contained feature identifiers and the number of reads mapped to them as well as some statistics on how many reads were dropped due to quality or ambiguous mapping.  Something peculiar that should be brought up is that the technical replicates had exactly the same number of reads attributed to each feature.  This means that they were exactly the same, with absolutely no variance between them.  This seems suspicious since there ought to be at least a small amount of variance simply by doing two different runs in the sequencer with the same sample.  They were nonetheless used in the expression analysis as nothing in the metadata indicates that there should be any issue with the replicates.

With the reads counted, the next step is to do the differential expression analysis.

## 7. RNA differential expression analysis

A differential expression analysis is used to figure out the difference in gene expression between two or more states.  In this analysis, there are two states: _L. ferriphilum_ growing in a continuous culture with iron supplements and in flasks containing chalcopyrite.  The point of a differential expression analysis is to find which genes are significantly differentially expressed between the states and the degree of the difference.  Several different tools and packages have been developed for this type of analysis, such as edgeR and Limma, but for this analysis the DESeq2 R package is used.  R is a programming language that is widely used for statistics and making graphs and DESeq2 is a fairly easy-to-use package for differential expression analysis.

The first step of the analysis was to take the lists from HTSeq and putting them into a single table.  As there were technical replicates, these needed to be included in the analysis.  However, as mentioned in part 5, they were a bit suspicious, so the analysis was done in two ways: First by summing the reads counts from replicates of the same analysis and then by throwing out the replicate.  The former gives more significant results and should be fine if the replicate is correct.  The second is more certain, however.  Below is the head of the resulting table for the summed replicates:

_**Table 3.**  The head of the count table with collapsed replicates.  The other one is the same but with half the number of reads in each cell._

| gene_id | reactor1 | reactor2 | leaching1 | leaching2 | reactor3 |
|---------|----------|----------|-----------|-----------|----------|
| BDKBJLID_00001 | 410 | 312 | 3154 | 2622 | 366 |
| BDKBJLID_00002 | 610 | 332 | 3274 | 2478 | 424 |
| BDKBJLID_00003 | 60 | 36 | 822 | 972 | 50 |
| BDKBJLID_00004 | 210 | 132 | 1676 | 1194 | 168 |
| BDKBJLID_00005 | 176 | 86 | 686 | 712 | 122 |


Another table that was needed for the analysis was one that gives DESeq2 information on which column corresponds to which condition.  This was a simple table that can be seen below:

_**Table 4.** The condition table.  Here, DESeq2 is told which condition each column corresponds to and whether the reads used were paired-end or single (though only paired-end were used, making it a bit superfluous)._

|         | condition | type |
|---------|-----------|------|
| reactor1 | bioreactor | Paired_end |
| reactor2 | bioreactor | Paired_end |
| leaching1 | Mineral_leaching | Paired_end |
| leaching2 | Mineral_leaching | Paired_end |
| reactor3 | bioreactor | Paired_end |


The following R code was used to perform the analysis:

```
dds <- DESeqDataSetFromMatrix(countData = cts,
                               colData = coldata,
                               design = ~ condition)

dds <- DESeq(dds)
res <- results(dds, contrast = c("condition", "bioreactor", "Mineral_leaching"))
```

Here, cts corresponds to the table of counts and coldata to the table of conditions.  dds is an object created from this data that the differential expression analysis is carried out on and res holds the resulting data.  Below, we can see a summary of the data from both versions of the analysis, first with collapsed replicates and then without replicates:

```
out of 2521 with nonzero total read count
adjusted p-value < 0.1
LFC > 0 (up)       : 408, 16%
LFC < 0 (down)     : 405, 16%
outliers [1]       : 0, 0%
low counts [2]     : 0, 0%
(mean count < 0)


out of 2521 with nonzero total read count
adjusted p-value < 0.1
LFC > 0 (up)       : 383, 15%
LFC < 0 (down)     : 378, 15%
outliers [1]       : 0, 0%
low counts [2]     : 98, 3.9%
(mean count < 9)
```

Clearly, there are more significant hits when the replicates are collapsed but the difference is not very large.  A fair number of genes are found to be differentially expressed, ~800 genes, which makes up around a third of the annotated genes in the _L. ferriphilum_ genome.  Next, a PCA analysis was done to see if the biological replicates from the two states grouped together.

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/differential_expression/pca_plot.jpeg)

_**Image 12.**  A PCA plot of the data.  The two different states form very clear groups along PC1, showing that they do indeed differ._

On the plot, it is clear that the sample from the two states differ greatly, as they split clearly along PC1 which covers 86% of the variance.  This suggests that _L. ferriphilum_ does indeed exhibit different behaviour in these two states with regards to gene expression.  The next step is to check if there is differential expression in the metabolic systems of interest in this analysis.  Tables S1-S8 from the article have information on which genes belong to these systems and so the information was used to find the corresponding genes in the new annotation.  This information was then used to plot the log2 fold change for each gene in each category.  This allows a comparison with a similar plot from the article.  

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/differential_expression/RNA_expr_plot.jpeg)

_**Image 13.**  Log2 fold change expression according to category for collapsed replicate data.  This plot and the following are jiggled for visual clarity, the horizontal position of data points is only relevant to categories._

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/differential_expression/RNA_expr_plot_norepl.jpeg)

_**Image 14.**  Log2 fold change expression according to category for data without technical replicate._

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/differential_expression/RNA_expr_plot_norepl.jpeg)

_**Image 15.**  Log2 fold change expression according to category from the article.  This plot shows data for both RNA and protein differential expression but only the RNA part was replicated in this analysis._

The plots show that the results from this analysis are quite similar to those from the article though there are a few exceptions, for example the oxidative stress response shows two significantly expressed genes in this analysis that are not present in the plot from the article.  This suggests that either the mapping of genes between the genomes was not entirely correct or there are some genes that were present in the article tables that were not used for the final analysis.  Regardless, the main results are similar.  Most genes that are significantly differentially expressed between the two states are not highly expressed.  The biggest differences seem to be in metal resistance and motility, where expression was much higher for the bacteria from the bioleaching flasks.  It does seem reasonable that the genes in the metal resistance pathway are highly expressed given the presence of copper in the bioleaching solution as chalcopyrite was broken down.

This was the final step of the analysis.  For interpretation of the results, see the discussion section.



