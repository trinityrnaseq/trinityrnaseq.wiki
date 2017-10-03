# Differential Transcript Usage via SuperTranscripts

Using SuperTranscripts, we can explore differential transcript usage (DTU).  Differential transcript usage analysis is complementary to differential gene expression (DGE) and differential transcript expression (DTE) analysis.  For details on how DTU, DGE, and DTE compare, see ["Differential analyses for RNA-seq: transcript-level estimates improve gene-level inferences" by Soneson, Love, and Robinson; F1000 2016](https://f1000research.com/articles/4-1521/v2).  A figure from this paper shown below illustrates the differences between them.

<img src="images/DGE_DTE_DTU.png" width=250 />

In short, DTU always involves DTE but not always DGE;  in the case of isoform switching, it's possible for the overall output of gene expression to remain the same but different isoforms will be expressed.  As shown in [Davidson et al.](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-017-1284-1), by applying [DEX-Seq](https://bioconductor.org/packages/release/bioc/html/DEXSeq.html) to Supertranscripts, we can explore differential transcript usage via different transcript segments showing up with statistically significant differences in read coverage in response to some condition or treatment.

