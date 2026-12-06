---
title: "Research"
permalink: /research/
author_profile: true
---

My research is broadly about **valid and efficient statistical inference under adaptivity**. Modern data analysis is rarely a fixed procedure specified before seeing the data: researchers explore, fit flexible models, select promising subgroups or targets, and sometimes use the results to decide what data to collect next. I am interested in statistical methods that preserve rigorous uncertainty quantification without giving up this flexibility.

## Adaptive and selective inference

A central question in my work is how to perform inference after the data have influenced *what* we decide to study. My paper [**Chiseling: Powerful and Valid Subgroup Selection via Interactive Machine Learning**](https://arxiv.org/abs/2509.19490), with Asher Spector and Lucas Janson, studies this problem for subgroup discovery. Chiseling lets an analyst iteratively refine a candidate subgroup using essentially arbitrary prior information or machine-learning tools while retaining a rigorous guarantee for the final selected subgroup.

More generally, I am interested in methods that recycle information efficiently across exploration and confirmation rather than relying on a single rigid sample split. Current work in this direction studies sequential data splitting and related approaches to adaptive target selection.

## Causal inference and data-adaptive targets

Many of the adaptive-selection questions I care about arise naturally in causal inference. Examples include discovering treatment-effect heterogeneity, choosing target populations or policies, and selecting scientifically meaningful causal summaries after learning from the data. I am interested in procedures that allow these targets to be chosen flexibly while still supporting valid and useful inference.

My work with José Zubizarreta has also studied robustness across multiple causal estimands and sensitivity analyses.

## Sequential inference and adaptive data collection

A related direction asks what changes when analysis and data collection happen repeatedly over time. I am interested in anytime-valid inference, e-values and e-processes, adaptive multiple testing, and statistical designs that coordinate *where to collect information* with *which scientific claims are currently most promising*. One motivation is high-throughput experimentation, where the space of possible experiments and hypotheses can be very large.

## Statistical genetics and biological discovery

Before my PhD, I spent three years in the Finucane Lab at the Broad Institute working on statistical genetics and computational biology. This work included [PoPS](https://doi.org/10.1038/s41588-023-01443-6), a method for prioritizing causal genes at GWAS loci; functionally informed fine-mapping of eQTLs using the [expression modifier score](https://doi.org/10.1038/s41467-021-23134-8); and a large Perturb-seq study of coronary artery disease genes and endothelial-cell programs published in [Nature](https://doi.org/10.1038/s41586-024-07022-x).

These applications continue to motivate my methodological interests: they involve large hypothesis spaces, complex predictive structure, and scientific decisions that are naturally adaptive.

See my [publications](/publications/) for papers and preprints.
