---
layout: archive
title: "Software"
permalink: /software/
author_profile: true
---



### 4. Deep-MOTIFs: a <ins>Deep</ins> learning framework for <ins>M</ins>ulti-<ins>O</ins>mics in<ins>T</ins>egrat<ins>I</ins>on <ins>F</ins>or auti<ins>S</ins>m

<p align="center">
  <a href="https://github.com/han16/Deep-MOTIFs" target="_blank">
    <img src="https://han16.github.io/shengtonghan.github.io/images/Han2026_deepmotifs.png?raw=true" 
         alt="Deep-MOTIFs workflow" style="width: 450px;">
  </a>
</p>

Multi-omics integration is challenging because the input data can come in different formats, e.g. genetic variants, gene expression transcriptome data, and so on. More importantly, these data are not independent. In this work, we propose a deep learning framework, [Deep-MOTIFs](https://github.com/shan-team/Deep-MOTIFs) to integrate multi-omics data in the context of autism risk gene prediction, but also appliable to other traits and diseases as long as multi-omics data are available. The basic idea is that when train Deep-MOTIFs, curated SFARI ASD genes were used as positive labels, but what genes could be used as negative labels? Many approaches used a subset of the rest of gene as negative labels, but these genes could be risk genes to be discovered, therefore, we used "non-risk genes" in other studies only as weak negative reference labels for empirical-prior calibration and the remaining genome-wide genes as unlabeled candidates that may contain undiscovered ASD risk genes.  This kind of label structure forms the core idea of Bayesian-guided positive-unlabeled formulation of Deep-MOTIFs. We benchmarked Deep-MOTIFs to many other approaches to demonstrate the improved power. 
 


**Reference paper**: Shengtong Han, Di Wang, Wenhui Sheng, Nathanael Chu, [Integrating multi-omics data through deep learning with applications to autism risk gene prioritization](https://doi.org/10.1093/bib/bbag588), Briefings in Bioinformatics, Volume 27, Issue 5, September 2026, bbag588, https://doi.org/10.1093/bib/bbag588. 



### 3. MIRAGE: an R package for <ins>MI</ins>xture model based <ins>R</ins>are variant <ins>A</ins>nalysis on <ins>GE</ins>nes

<p align="center">
  <a href="https://xinhe-lab.github.io/mirage/" target="_blank">
    <img src="https://han16.github.io/shengtonghan.github.io/images/MIRAGEworkflow.png?raw=true" 
         alt="MIRAGE workflow" style="width: 450px;">
  </a>
</p>

Many computational methods exist for rare variant association test and require the collapsing of rare variants to boost the statistical power. Without knowing the effect size and directionality, variant collapsing can be problematic, in particular when very few variants （e.g. one or two variants） are true risk variants.   <span style="background-color: yellow; color: black;"> MIRAGE </span> is proposed to aggregate the association evidence of every single variant, completely removing the need of variant collapsing. In addition, total allele counts（summary numbers) across all individuals at every single locus are required as input (no individual level genotype data needed as for many other approaches), that makes it more applicable to many published datasets with only total variant counts available. Through simulations, MIRAGE is more sensitive to the sparse signal, compared to other methods. [[read more]](https://xinhe-lab.github.io/mirage/index.html). 


**[MIRAGE_v2](https://github.com/shan-team/mirageV2) is an updated version of MIRAGE that optimized the algorithm and runs much faster.** 

**Reference paper**: Han S, Sun X, Sloofman L ...
[MIRAGE: A Bayesian statistical method for gene-level rare-variant analysis incorporating functional annotations](https://www.cell.com/ajhg/fulltext/S0002-9297(25)00438-0). 
The American Journal of Human Genetics, 2025; 113, 168-183. 





### 2. GEARS: an R package for  <ins>G</ins>aussian differ<ins>E</ins>nti<ins>A</ins>l netwo<ins>R</ins>k analysi<ins>S</ins>



<p align="center">
  <a href="https://github.com/han16/GEARS" target="_blank">
    <img src="https://han16.github.io/shengtonghan.github.io/images/gears.png?raw=true" 
         alt="MIRAGE workflow" style="width: 450px;">
  </a>
</p>





GEARS is a Bayesian approach to reconstruct Gaussian Bayesian network and compare two networks (identical or differential) with graph ordering unknown. [[read more]](https://github.com/han16/GEARS)

### 1. BBNI: an R package for <ins>B</ins>ayesian  <ins>B</ins>oolean  <ins>N</ins>etwork <ins>I</ins>nference




<p align="center">
  <a href="https://shan-team.github.io/BBNI/" target="_blank">
    <img src="https://han16.github.io/shengtonghan.github.io/images/BNdiagram.JPG?raw=true" 
         alt="MIRAGE workflow" style="width: 450px;">
  </a>
</p>



BBNI is a Bayesian approach for Boolean network reconstruction. It employs MCMC to sample the posterior distribution of both the network topology and transition functions, thus takes into account the data random noise and model uncertainty. [[read more]](https://shan-team.github.io/BBNI/)

**Reference paper**: Han S, Wong RKW, Lee TCM, Shen L, Li S-YR, Fan X (2014). A Full
  Bayesian Approach for Boolean Genetic Network Inference. PLoS ONE
  9(12): e115806. doi:10.1371/journal.pone.0115806


