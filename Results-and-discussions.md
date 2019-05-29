## Metabolic capabilities

_L. ferriphilum_ is known to live in fairly extreme environments with a pH growth optimum of 1.4 to 1.8 and as ferrous iron is it's only source of energy it also lives in very metal rich environments.  This type of environment also tends to cause a large amount of reactive oxygen species (ROS) to form.  _L. ferriphilum_ must deal with all of these dangers and still grow.  The systems required to deal with these issues are well known in other species but they haven't been explored in _L. ferriphilum_ or it's close relatives and as such are worth exploring here.  Other interesting pathways that lack exploration are nitrogen and carbon dioxide fixating pathways.  _L. ferriphilum_ also has potential for use in biomining where a critical part of the process is biofilm formation on the ore.  For these reasons, these systems were explored in the article and will be discussed further here.

To get a better overview of the metabolic pathways in question, information from the annotation output from EggNOG-mapper was used.  This annotation software gives KEGG ID numbers along with functional annotation and these IDs can be fed into a pathway mapper provided by KEGG.  The output is different metabolic pathway maps with reactions that are present in the list highlighted.  This was used to explore the systems annotated in the genome.

!!!Insert carbon fixation pathway picture here!!!

_**Image 1.**  The carbon fixation pathways in _L. ferriphilum_.  Enzymes/reactions present in _L. ferriphilum_ are highlighted in green._

As the image above shows, a version of the carbon fixation pathway is entirely present in _L. ferriphilum_.  It appears to be a part of the TCA cycle and seems to be very whole, there are no missing reactions as often is the case in pathway mapping.  _L. ferriphilum_ is known to fix carbon dioxide and this suggests that it uses the TCA cycle to do so.  This is in agreement with the results of the article, which also confirms that the genes in the pathway are highly expressed.

!!!Insert nitrogen fixation pathway here!!!

_**Image 2.**  The nitrogen fixation pathway in _L. ferriphilum_._

Nitrogen fixation also appears to be present in _L. ferriphilum_, as expected.  It appears able to reduce extracellular nitrite to ammonia though it apparently lacks the ability to reduce nitrate.  This is likely a useful ability of _L. ferriphilum_ for biomining purposes as there won't be any need to add ammonia to any solution.  



## Differential expression

The next step is to check if there is differential expression in the metabolic systems of interest in this analysis.  Tables S1-S8 from the article have information on which genes belong to these systems and so the information was used to find the corresponding genes in the new annotation.  This information was then used to plot the log2 fold change for each gene in each category.  This allows a comparison with a similar plot from the article.  

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/differential_expression/RNA_expr_plot.jpeg)

_**Image 13.**  Log2 fold change expression according to category for collapsed replicate data.  This plot and the following are jiggled for visual clarity, the horizontal position of data points is only relevant to categories._

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/differential_expression/RNA_expr_plot_norepl.jpeg)

_**Image 14.**  Log2 fold change expression according to category for data without technical replicate._

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/differential_expression/RNA_expr_plot_norepl.jpeg)

_**Image 15.**  Log2 fold change expression according to category from the article.  This plot shows data for both RNA and protein differential expression but only the RNA part was replicated in this analysis._

The plots show that the results from this analysis are quite similar to those from the article though there are a few exceptions, for example the oxidative stress response shows two significantly expressed genes in this analysis that are not present in the plot from the article.  This suggests that either the mapping of genes between the genomes was not entirely correct or there are some genes that were present in the article tables that were not used for the final analysis.  Regardless, the main results are similar.  Most genes that are significantly differentially expressed between the two states are not highly expressed.  The biggest differences seem to be in metal resistance and motility, where expression was much higher for the bacteria from the bioleaching flasks.  It does seem reasonable that the genes in the metal resistance pathway are highly expressed given the presence of copper in the bioleaching solution as chalcopyrite was broken down.

## General discussion

This analysis had the main goal of replicating the analysis of the paper by Christel et al, verify their results and, if possible, improve upon them.  The results of the analysis, as seen in the analysis portion of this wiki, agree almost completely with the results of the paper.  The most pressing general concern is that there do appear to be some issues with the quality of the data.  The quality of the DNA reads was deemed to low for an assembly, though this might be because these were PacBio reads, and there are also some issues with the RNA data.  This is concerning as one of the main goals of the original paper was to produce a high-quality reference genome for _L. ferriphilum_.  

Despite these potential issues, the analysis of the data was successful.  As the other two goals of the paper were to analyze the metabolic capabilities of _L. ferriphilum_ and to understand it's behaviour in two different settings, these will be discussed below.

