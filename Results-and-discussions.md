## Metabolic capabilities

_L. ferriphilum_ is known to live in fairly extreme environments with a pH growth optimum of 1.4 to 1.8 and as ferrous iron is it's only source of energy it also lives in very metal rich environments.  This type of environment also tends to cause a large amount of reactive oxygen species (ROS) to form.  _L. ferriphilum_ must deal with all of these dangers and still grow.  The systems required to deal with these issues are well known in other species but they haven't been explored in _L. ferriphilum_ or it's close relatives and as such are worth exploring here.  Other interesting pathways that lack exploration are nitrogen and carbon dioxide fixating pathways.  _L. ferriphilum_ also has potential for use in biomining where a critical part of the process is biofilm formation on the ore.  For these reasons, these systems were explored in the article and will be discussed further here.

To get a better overview of the metabolic pathways in question, information from the annotation output from EggNOG-mapper was used.  This annotation software gives KEGG ID numbers along with functional annotation and these IDs can be fed into a pathway mapper provided by KEGG.  The output is different metabolic pathway maps with reactions that are present in the list highlighted.  This was used to explore the systems annotated in the genome.  Due to lack of time, only information from EggNOG-mapper was used and nothing from the Prokka annotation.  This may be a cause for some degree of error and it should also be kept in mind that the holes that may be observed in the pathway maps may actually have corresponding genes present in _L. ferriphilum_ but are not found due to incorrect annotation.

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/pathway_mapping/Carbon_fixation.png)

_**Image 1.**  The carbon fixation pathways in _L. ferriphilum_.  Enzymes/reactions present in _L. ferriphilum_ are highlighted in green._

As the image above shows, a version of the carbon fixation pathway is entirely present in _L. ferriphilum_.  It appears to be a part of the TCA cycle and seems to be very whole.  _L. ferriphilum_ is known to fix carbon dioxide and this suggests that it uses the TCA cycle to do so.  This is in agreement with the results of the article, which also confirms that the genes in the pathway are highly expressed in both groups of the differential expression experiment.  

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/pathway_mapping/nitrogen_fixation.png)

_**Image 2.**  The nitrogen fixation pathway in _L. ferriphilum_._

Nitrogen fixation also appears to be present in _L. ferriphilum_, as expected.  It appears able to reduce extracellular nitrite to ammonia though it apparently lacks the ability to reduce nitrate.  This, along with the carbon dioxide fixation pathway, would allow _L. ferriphilum_ to get all needed carbon and nitrogen from the environment without needing sugars or amino acids.  Given that it is known to be able to survive on only iron oxidation as an energy source, this makes a great deal of sens.

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/pathway_mapping/metal_resistance.png)

_**Image 3.**  Several metal resistance pathways in _L. ferripilum_._

Metal resistance genes are clearly present in _L. ferriphilum_, as seen on image 3, but the pathways are not very whole.  This may be due to incompleteness or errors in the annotation or differences in pathway structure from the model pathways.  There is, however, clear evidence of their presence and these genes should be examined further for better understanding of the pathway.

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/pathway_mapping/proton_pumping.png)

_**Image 4.**  Oxidative phosphorylation pathway in _L. ferriphilum_.  This pathway both allows for production of ATP and pumping out protons against the proton gradient._

As _L. ferriphilum_ lives in higly acidic conditions but needs to maintain an intracellular pH of 7, it needs to be able to pump protons out against the proton gradient or keep them from entering.  It can pump out protons using the oxidative phosphorylation pathway, which also serves to produce ATP with the electrons acquired by oxidizing iron.  It may also do so by maintaining a positive membrane potential that repels protons by importing potassium (K<sup>+</sup>).

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/pathway_mapping/biofilm_formation.png)

_**Image 5.**  A possible biofilm formation pathway from _L. ferripilum_.  This one is based on the pathway from _Vibrio cholera_ but is the most whole version of the pathway available through the KEGG pathway maps._

Biofilm formation is another important feature of _L. ferriphilum_.  It is required for it to be able to extract iron from ores and compounds such as chalcopyrite (CuFeS<sub>2</sub>).  One version of the biofilm formation pathway is shown above and it seems to be relatively whole, indicating that the pathway _L. ferriphilum_ uses is at least highly similar to the one from _Vibrio cholera_.  This gives greater insight into the process of forming biofilms for this species.

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/pathway_mapping/quorum_sensing.png)

_**Image 6.**  One version of a quorum sensing pathway that appears to be mostly present in _L. ferriphilum_._

A biofilm is a community of microbes and therefore requires communication between individual bacteria for it to form.  Quorum sensing is one way in which this is accomplished, allowing a bacteria to sense when a large enough number of others are present for beginning biofilm formation by activating genes in that pathway.  This system seems to be present in _L. ferriphilum_ and the image above shows one such pathway that it seems to have, confirming that it is capable of using quorum sensing.

Other systems that have been annotated are genes for flagellar formation and movement as well as chemotaxis and a large number of metabolic systems.  All in all, the assembly and annotation of the _L.ferriphilum_ has increased understanding of the systems that allos the bacteria to survive and thrive in the extreme conditions of it's environment.  



## Differential expression analysis

The differential expression analysis showed that there was a large difference in the expression of the two groups of _L. ferriphilum_ in the continuous-culture and the bioleaching flasks.  In order to better understand the differences in expression for the genes involved in systems of particular interest to this analysis, the author used the annotation information to split the genes into several functional categories, listed in tables S1-S8 in the article, and plotted the log2 fold change in expression for each gene in each category, see image 7.  In order to compare the results of this analysis to the paper, a similar plot was created based on the data generated during the analysis for both the collapsed read version of the data and the one replicate version.  With this, the results can be compared and interpreted.

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/differential_expression/RNA_expr_plot_article.png)

_**Image 7.**  Log2 fold change expression according to category from the article.  This plot shows data for both RNA and protein differential expression but only the RNA part was replicated in this analysis._

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/differential_expression/RNA_expr_plot.jpeg)

_**Image 8.**  Log2 fold change expression according to category for collapsed replicate data.  This plot and the following are jiggled for visual clarity, the horizontal position of data points is only relevant to categories._

![](https://github.com/ArnarKSSandholt/GenomeAnalysis/blob/master/analyses/differential_expression/RNA_expr_plot_norepl.jpeg)

_**Image 9.**  Log2 fold change expression according to category for data without technical replicate._

The plots show that the results from this analysis are quite similar to those from the article though there are a few exceptions, for example the oxidative stress response shows two significantly expressed genes in this analysis that are not present in the plot from the article.  This suggests that either the mapping of genes between the genomes was not entirely correct or there are some genes that were present in the article tables that were not used for the final analysis.  Regardless, the main results are similar.  

Most genes that are significantly differentially expressed between the two goups are not highly expressed.  The biggest differences seem to be in metal resistance, motility, chemotaxis and polysaccharides, where expression was much higher for the samples from the bioleaching flasks.  It does seem reasonable that the genes in the metal resistance pathway are highly expressed given the presence of copper in the bioleaching solution as chalcopyrite was broken down.  Chemotaxis and motility may be due to movement towards the chalcopyrite or away from portions of the solution that had grown too toxic.  Finally, the polysaccharides genes likely have higher expression due to the need to form a biofilm in the bioleaching flasks.  The experiment shows that the behaviour of _L. ferriphilum_ does differ between the two conditions, though less than might be expected and it is likely worth conducting more experiments to analyse it more thoroughly.



## General discussion

This analysis had the main goal of replicating the analysis of the paper by Christel et al, verify their results and, if possible, improve upon them.  The results of the analysis, as seen in the analysis portion of this wiki, agree almost completely with the results of the paper.  The most pressing general concern is that there do appear to be some issues with the quality of the data.  The quality of the DNA reads was deemed to low for an assembly, though this might be because these were PacBio reads, and there were also some issues with the RNA data, namely that the technical replicates were entirely identical.  This is concerning as one of the main goals of the original paper was to produce a high-quality reference genome for _L. ferriphilum_ and low quality data will never give high quality results.

Despite these issues, the replication of the analysis was successful and went relatively smoothly.  This was undeniably a learning experience and it was interesting and refreshing to be able to work with a "real-world" problem.  

