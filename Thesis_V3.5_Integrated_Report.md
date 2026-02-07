# Thesis v3.5 Integrated Report

This report integrates all exported pLDDT and multivariate figures with formal interpretation and APA-style citation support.

## Purpose and Positioning
- This version is a thesis-turned literature review update built to be reusable for future scientific extension.
- It is intentionally written as a portfolio-level demonstration of advanced multivariate reasoning in biological data analysis.
- Every major interpretive claim is paired with source attribution.

## Methodological Foundation
- pLDDT is interpreted as model confidence rather than direct molecular dynamics (Jumper et al., 2021; Abramson et al., 2024; Mariani et al., 2013).
- Species-level statistical contrasts use rank-based nonparametrics with multiplicity control (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995).
- Matrix-level synthesis uses correlation and PCA diagnostics (Spearman, 1904; Jolliffe & Cadima, 2016).

## Evidence Basis for the Cross-Figure Conclusion
- Claim: Across figures, the analysis suggests structured species-level OXPHOS confidence differences from convergent descriptive and inferential evidence. Source basis: per-gene distributions + rank tests + matrix diagnostics (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995; Spearman, 1904; Jolliffe & Cadima, 2016).
- Claim: Biological relevance is framed in Typhlatya adaptation context. Source basis: prior physiology, distribution, and phylogeographic literature (Chavez-Solis et al., 2022; Chavez-Solis et al., 2020; Jurado-Rivera et al., 2017).

## Specific Cross-Figure Synthesis (What This Means, Exactly)
- Where structured architecture was found: convergent evidence across per-gene species contrasts (Kruskal + BH) and matrix-level organization (clustered heatmap, correlation matrix, PCA, and LOO stability diagnostics).
- Strongest observed gene-level shifts by cross-species range: Cytochrome c oxidase polypeptide (range=6.74); NADH-ubiquinone oxidoreductase chain 4L (range=5.46); NADH dehydrogenase subunit 6 (range=2.52).
- Genes with FDR-supported between-species signal in this dataset: ATP synthase protein 8; ATP synthase subunit a; Complex III subunit 3; Cytochrome c oxidase polypeptide; NADH dehydrogenase subunit 6; NADH-ubiquinone oxidoreductase chain 1; NADH-ubiquinone oxidoreductase chain 4L.
- Genes comparatively conserved or weaker in this dataset: COX1; Cytochrome b.
- Genes with inferential status unavailable under current replicate constraints: none.
- What coherence shows: independent multivariate views recover compatible organization of species and genes rather than contradictory patterns.
- Review framing: this document is a thesis-turned literature review and reproducible demonstration workflow intended for future reuse and extension.
- Working hypothesis: adaptation-relevant differentiation in Typhlatya is pathway- and gene-specific, not globally uniform across all OXPHOS genes.
- Specific dzilamensis mixed-profile definition in this dataset: higher-rank genes = Cytochrome c oxidase polypeptide; NADH dehydrogenase subunit 6; mid-rank genes = ATP synthase protein 8; ATP synthase subunit a; COX1; NADH-ubiquinone oxidoreductase chain 4L; lower-rank genes = Complex III subunit 3; Cytochrome b; NADH-ubiquinone oxidoreductase chain 1.

## dzilamensis-Focused Summary
- In this integrated PCA score space, dzilamensis is located at PC1=0.893, PC2=-1.147 (Jolliffe & Cadima, 2016).
- Interpretation: dzilamensis follows a gene-specific mosaic profile rather than a uniform high/low direction.

### dzilamensis Rank Snapshot by Gene

- ATP synthase protein 8: dzilamensis rank 3/6 (72.71); top garciai (73.43), bottom miravetensis (71.56).
- ATP synthase subunit a: dzilamensis rank 3/6 (82.33); top pearsei (83.15), bottom miravetensis (81.85).
- Complex III subunit 3: dzilamensis rank 6/6 (96.92); top garciai (97.82), bottom dzilamensis (96.92).
- COX1: dzilamensis rank 3/6 (95.98); top galapagensis (96.05), bottom miravetensis (95.73).
- Cytochrome b: dzilamensis rank 5/6 (97.37); top galapagensis (97.52), bottom pearsei (97.36).
- Cytochrome c oxidase polypeptide: dzilamensis rank 2/5 (79.61); top iliffei (81.74), bottom galapagensis (75.01).
- NADH dehydrogenase subunit 6: dzilamensis rank 2/6 (78.98); top garciai (80.18), bottom miravetensis (77.67).
- NADH-ubiquinone oxidoreductase chain 1: dzilamensis rank 5/6 (87.76); top galapagensis (88.44), bottom miravetensis (87.72).
- NADH-ubiquinone oxidoreductase chain 4L: dzilamensis rank 3/6 (84.48); top garciai (85.37), bottom galapagensis (79.91).

## Gene Identity and Biological Context Used in This Report
- ATP synthase protein 8: Complex V annotation context. (NCBI Gene (MT-ATP8)).
- ATP synthase subunit a: Complex V annotation context. (NCBI Gene (MT-ATP6)).
- Complex III subunit 3: Complex III-associated annotation context. (NCBI Gene (UQCRQ)).
- COX1: Complex IV annotation context. (NCBI Gene (MT-CO1)).
- Cytochrome b: Complex III annotation context. (NCBI Gene (MT-CYB)).
- Cytochrome c oxidase polypeptide: Complex IV-associated annotation context. (NCBI Gene (MT-CO3)).
- NADH dehydrogenase subunit 6: Complex I annotation context. (NCBI Gene (MT-ND6)).
- NADH-ubiquinone oxidoreductase chain 1: Complex I annotation context. (NCBI Gene (MT-ND1)).
- NADH-ubiquinone oxidoreductase chain 4L: Complex I annotation context. (NCBI Gene (MT-ND4L)).

## Orthogonal Validation Clarification
- PCA orthogonality is a mathematical axis property; it is not validation by itself.
- Orthogonal validation means independent evidence streams testing the same biological claim.
- Recommended future directions: expanded taxa, independent structure pipelines, evolutionary tests, and phenotype linkage.

## Figure-by-Figure Interpretation

### plddt_hist_ATP_synthase_protein_8.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_hist_ATP_synthase_protein_8.png)

Histogram interpretation: This panel shows residue-level confidence distribution shape by species for this gene (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 71.56 to 73.43 (range 1.87). Highest mean: garciai (73.43); lowest mean: miravetensis (71.56). Kruskal-Wallis p=0.0319, BH-FDR=0.0410. Gene context: ATP synthase protein 8 is treated here as a Complex V (ATP synthase) annotation. ATP synthase-associated mitochondrial subunit annotation used to track species-level confidence behavior in oxidative phosphorylation models. (NCBI Gene (MT-ATP8)) These distribution-level comparisons are evaluated with rank-based inference and FDR control (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995) .

### plddt_box_ATP_synthase_protein_8.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_box_ATP_synthase_protein_8.png)

Boxplot interpretation: This panel summarizes species-level central tendency and spread for residue-level pLDDT (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 71.56 to 73.43 (range 1.87). Highest mean: garciai (73.43); lowest mean: miravetensis (71.56). Kruskal-Wallis p=0.0319, BH-FDR=0.0410. Gene context: ATP synthase protein 8 is treated here as a Complex V (ATP synthase) annotation. ATP synthase-associated mitochondrial subunit annotation used to track species-level confidence behavior in oxidative phosphorylation models. (NCBI Gene (MT-ATP8)) Interpret this panel as a comparative ranking tool across species, not as direct proof of molecular mechanism.

### plddt_hist_ATP_synthase_subunit_a.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_hist_ATP_synthase_subunit_a.png)

Histogram interpretation: This panel shows residue-level confidence distribution shape by species for this gene (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 81.85 to 83.15 (range 1.30). Highest mean: pearsei (83.15); lowest mean: miravetensis (81.85). Kruskal-Wallis p=5.14e-13, BH-FDR=9.26e-13. Gene context: ATP synthase subunit a is treated here as a Complex V (ATP synthase) annotation. ATP synthase proton-translocation machinery annotation used as a cross-species confidence comparator. (NCBI Gene (MT-ATP6)) These distribution-level comparisons are evaluated with rank-based inference and FDR control (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995) .

### plddt_box_ATP_synthase_subunit_a.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_box_ATP_synthase_subunit_a.png)

Boxplot interpretation: This panel summarizes species-level central tendency and spread for residue-level pLDDT (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 81.85 to 83.15 (range 1.30). Highest mean: pearsei (83.15); lowest mean: miravetensis (81.85). Kruskal-Wallis p=5.14e-13, BH-FDR=9.26e-13. Gene context: ATP synthase subunit a is treated here as a Complex V (ATP synthase) annotation. ATP synthase proton-translocation machinery annotation used as a cross-species confidence comparator. (NCBI Gene (MT-ATP6)) Interpret this panel as a comparative ranking tool across species, not as direct proof of molecular mechanism.

### plddt_hist_Complex_III_subunit_3.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_hist_Complex_III_subunit_3.png)

Histogram interpretation: This panel shows residue-level confidence distribution shape by species for this gene (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 96.92 to 97.82 (range 0.91). Highest mean: garciai (97.82); lowest mean: dzilamensis (96.92). Kruskal-Wallis p=5.89e-32, BH-FDR=5.30e-31. Gene context: Complex III subunit 3 is treated here as a Complex III (cytochrome bc1-associated annotation) annotation. Complex III-associated annotation used to evaluate species-level variation in electron-transfer system confidence. (NCBI Gene (UQCRQ)) These distribution-level comparisons are evaluated with rank-based inference and FDR control (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995) .

### plddt_box_Complex_III_subunit_3.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_box_Complex_III_subunit_3.png)

Boxplot interpretation: This panel summarizes species-level central tendency and spread for residue-level pLDDT (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 96.92 to 97.82 (range 0.91). Highest mean: garciai (97.82); lowest mean: dzilamensis (96.92). Kruskal-Wallis p=5.89e-32, BH-FDR=5.30e-31. Gene context: Complex III subunit 3 is treated here as a Complex III (cytochrome bc1-associated annotation) annotation. Complex III-associated annotation used to evaluate species-level variation in electron-transfer system confidence. (NCBI Gene (UQCRQ)) Interpret this panel as a comparative ranking tool across species, not as direct proof of molecular mechanism.

### plddt_hist_COX1.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_hist_COX1.png)

Histogram interpretation: This panel shows residue-level confidence distribution shape by species for this gene (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 95.73 to 96.05 (range 0.32). Highest mean: galapagensis (96.05); lowest mean: miravetensis (95.73). Kruskal-Wallis p=0.1733, BH-FDR=0.1733. Gene context: COX1 is treated here as a Complex IV (cytochrome c oxidase) annotation. Core cytochrome c oxidase subunit annotation commonly used in mitochondrial comparative analyses. (NCBI Gene (MT-CO1)) These distribution-level comparisons are evaluated with rank-based inference and FDR control (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995) .

### plddt_box_COX1.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_box_COX1.png)

Boxplot interpretation: This panel summarizes species-level central tendency and spread for residue-level pLDDT (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 95.73 to 96.05 (range 0.32). Highest mean: galapagensis (96.05); lowest mean: miravetensis (95.73). Kruskal-Wallis p=0.1733, BH-FDR=0.1733. Gene context: COX1 is treated here as a Complex IV (cytochrome c oxidase) annotation. Core cytochrome c oxidase subunit annotation commonly used in mitochondrial comparative analyses. (NCBI Gene (MT-CO1)) Interpret this panel as a comparative ranking tool across species, not as direct proof of molecular mechanism.

### plddt_hist_Cytochrome_b.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_hist_Cytochrome_b.png)

Histogram interpretation: This panel shows residue-level confidence distribution shape by species for this gene (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 97.36 to 97.52 (range 0.16). Highest mean: galapagensis (97.52); lowest mean: pearsei (97.36). Kruskal-Wallis p=0.0689, BH-FDR=0.0775. Gene context: Cytochrome b is treated here as a Complex III (cytochrome bc1) annotation. Cytochrome b-linked Complex III annotation for electron-transfer pathway context. (NCBI Gene (MT-CYB)) These distribution-level comparisons are evaluated with rank-based inference and FDR control (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995) .

### plddt_box_Cytochrome_b.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_box_Cytochrome_b.png)

Boxplot interpretation: This panel summarizes species-level central tendency and spread for residue-level pLDDT (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 97.36 to 97.52 (range 0.16). Highest mean: galapagensis (97.52); lowest mean: pearsei (97.36). Kruskal-Wallis p=0.0689, BH-FDR=0.0775. Gene context: Cytochrome b is treated here as a Complex III (cytochrome bc1) annotation. Cytochrome b-linked Complex III annotation for electron-transfer pathway context. (NCBI Gene (MT-CYB)) Interpret this panel as a comparative ranking tool across species, not as direct proof of molecular mechanism.

### plddt_hist_Cytochrome_c_oxidase_polypeptide.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_hist_Cytochrome_c_oxidase_polypeptide.png)

Histogram interpretation: This panel shows residue-level confidence distribution shape by species for this gene (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 75.01 to 81.74 (range 6.74). Highest mean: iliffei (81.74); lowest mean: galapagensis (75.01). Kruskal-Wallis p=3.95e-17, BH-FDR=1.18e-16. Gene context: Cytochrome c oxidase polypeptide is treated here as a Complex IV (cytochrome c oxidase-associated annotation) annotation. Cytochrome c oxidase polypeptide annotation used for Complex IV confidence-pattern comparisons. (NCBI Gene (MT-CO3)) These distribution-level comparisons are evaluated with rank-based inference and FDR control (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995) .

### plddt_box_Cytochrome_c_oxidase_polypeptide.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_box_Cytochrome_c_oxidase_polypeptide.png)

Boxplot interpretation: This panel summarizes species-level central tendency and spread for residue-level pLDDT (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 75.01 to 81.74 (range 6.74). Highest mean: iliffei (81.74); lowest mean: galapagensis (75.01). Kruskal-Wallis p=3.95e-17, BH-FDR=1.18e-16. Gene context: Cytochrome c oxidase polypeptide is treated here as a Complex IV (cytochrome c oxidase-associated annotation) annotation. Cytochrome c oxidase polypeptide annotation used for Complex IV confidence-pattern comparisons. (NCBI Gene (MT-CO3)) Interpret this panel as a comparative ranking tool across species, not as direct proof of molecular mechanism.

### plddt_hist_NADH_dehydrogenase_subunit_6.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_hist_NADH_dehydrogenase_subunit_6.png)

Histogram interpretation: This panel shows residue-level confidence distribution shape by species for this gene (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 77.67 to 80.18 (range 2.52). Highest mean: garciai (80.18); lowest mean: miravetensis (77.67). Kruskal-Wallis p=4.71e-08, BH-FDR=7.07e-08. Gene context: NADH dehydrogenase subunit 6 is treated here as a Complex I (NADH dehydrogenase) annotation. NADH dehydrogenase membrane-arm annotation for Complex I confidence-pattern analysis. (NCBI Gene (MT-ND6)) These distribution-level comparisons are evaluated with rank-based inference and FDR control (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995) .

### plddt_box_NADH_dehydrogenase_subunit_6.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_box_NADH_dehydrogenase_subunit_6.png)

Boxplot interpretation: This panel summarizes species-level central tendency and spread for residue-level pLDDT (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 77.67 to 80.18 (range 2.52). Highest mean: garciai (80.18); lowest mean: miravetensis (77.67). Kruskal-Wallis p=4.71e-08, BH-FDR=7.07e-08. Gene context: NADH dehydrogenase subunit 6 is treated here as a Complex I (NADH dehydrogenase) annotation. NADH dehydrogenase membrane-arm annotation for Complex I confidence-pattern analysis. (NCBI Gene (MT-ND6)) Interpret this panel as a comparative ranking tool across species, not as direct proof of molecular mechanism.

### plddt_hist_NADH-ubiquinone_oxidoreductase_chain_1.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_hist_NADH-ubiquinone_oxidoreductase_chain_1.png)

Histogram interpretation: This panel shows residue-level confidence distribution shape by species for this gene (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 87.72 to 88.44 (range 0.72). Highest mean: galapagensis (88.44); lowest mean: miravetensis (87.72). Kruskal-Wallis p=6.85e-16, BH-FDR=1.54e-15. Gene context: NADH-ubiquinone oxidoreductase chain 1 is treated here as a Complex I (NADH dehydrogenase) annotation. NADH-ubiquinone oxidoreductase chain annotation for Complex I species-comparison profiling. (NCBI Gene (MT-ND1)) These distribution-level comparisons are evaluated with rank-based inference and FDR control (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995) .

### plddt_box_NADH-ubiquinone_oxidoreductase_chain_1.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_box_NADH-ubiquinone_oxidoreductase_chain_1.png)

Boxplot interpretation: This panel summarizes species-level central tendency and spread for residue-level pLDDT (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 87.72 to 88.44 (range 0.72). Highest mean: galapagensis (88.44); lowest mean: miravetensis (87.72). Kruskal-Wallis p=6.85e-16, BH-FDR=1.54e-15. Gene context: NADH-ubiquinone oxidoreductase chain 1 is treated here as a Complex I (NADH dehydrogenase) annotation. NADH-ubiquinone oxidoreductase chain annotation for Complex I species-comparison profiling. (NCBI Gene (MT-ND1)) Interpret this panel as a comparative ranking tool across species, not as direct proof of molecular mechanism.

### plddt_hist_NADH-ubiquinone_oxidoreductase_chain_4L.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_hist_NADH-ubiquinone_oxidoreductase_chain_4L.png)

Histogram interpretation: This panel shows residue-level confidence distribution shape by species for this gene (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 79.91 to 85.37 (range 5.46). Highest mean: garciai (85.37); lowest mean: galapagensis (79.91). Kruskal-Wallis p=3.26e-31, BH-FDR=1.47e-30. Gene context: NADH-ubiquinone oxidoreductase chain 4L is treated here as a Complex I (NADH dehydrogenase) annotation. NADH-ubiquinone oxidoreductase chain annotation for Complex I species-comparison profiling. (NCBI Gene (MT-ND4L)) These distribution-level comparisons are evaluated with rank-based inference and FDR control (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995) .

### plddt_box_NADH-ubiquinone_oxidoreductase_chain_4L.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/plddt_box_NADH-ubiquinone_oxidoreductase_chain_4L.png)

Boxplot interpretation: This panel summarizes species-level central tendency and spread for residue-level pLDDT (Jumper et al., 2021; Mariani et al., 2013) . Mean pLDDT range across species is 79.91 to 85.37 (range 5.46). Highest mean: garciai (85.37); lowest mean: galapagensis (79.91). Kruskal-Wallis p=3.26e-31, BH-FDR=1.47e-30. Gene context: NADH-ubiquinone oxidoreductase chain 4L is treated here as a Complex I (NADH dehydrogenase) annotation. NADH-ubiquinone oxidoreductase chain annotation for Complex I species-comparison profiling. (NCBI Gene (MT-ND4L)) Interpret this panel as a comparative ranking tool across species, not as direct proof of molecular mechanism.

### pLDDT_PCA_biplot.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/pLDDT_PCA_biplot.png)

Legacy PCA interpretation: Species points and gene loading arrows summarize major covariance directions under dimensionality reduction (Jolliffe & Cadima, 2016) . Dropped gene(s) in legacy PCA due to missingness: Cytochrome c oxidase polypeptide . This panel is retained as historical context; the v3.5 multivariate section is the primary synthesis view.

### pLDDT_multivar_species_gene_zscore_heatmap.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/pLDDT_multivar_species_gene_zscore_heatmap.png)

Multivariate heatmap interpretation: Rows (species) and columns (genes) are jointly clustered after gene-wise standardization to expose cross-gene structure. This enables matrix-level comparison that is not visible in isolated single-gene plots (Jolliffe & Cadima, 2016; Spearman, 1904) . The ecological framing for species-level differences follows prior Typhlatya physiology and habitat-partitioning evidence (Chavez-Solis et al., 2022; Chavez-Solis et al., 2020; Jurado-Rivera et al., 2017) .

### pLDDT_multivar_gene_correlation_heatmap.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/pLDDT_multivar_gene_correlation_heatmap.png)

Correlation heatmap interpretation: This matrix quantifies monotonic co-variation among genes across species using Spearman correlation (Spearman, 1904) . FDR correction is applied to limit false positives under multiple comparisons (Benjamini & Hochberg, 1995) . Current FDR-significant pairs: 0 . Top absolute rho pairs: ATP synthase subunit a vs COX1 (rho=0.943, FDR=0.1730); ATP synthase protein 8 vs NADH dehydrogenase subunit 6 (rho=0.886, FDR=0.3392); COX1 vs NADH-ubiquinone oxidoreductase chain 1 (rho=0.771, FDR=0.6516) . Interpret this map as an effect-size prioritization framework rather than a confirmatory endpoint.

### pLDDT_multivar_gene_pairs_matrix.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/pLDDT_multivar_gene_pairs_matrix.png)

Pairs matrix interpretation: Each panel displays species-level pairwise behavior, while upper cells summarize rank-based association. This plot is primarily a diagnostic for leverage and shape in small-sample multivariate settings (Spearman, 1904) .

### pLDDT_multivar_PCA_scree.png

![](/Users/alexnunez/DEV/repos/updatedthesisnowlitreview/figures/pLDDT_multivar_PCA_scree.png)

Scree interpretation: PC1 explains 45.44 % and PC2 explains 19.80 %, for 65.25 % cumulative variance (Jolliffe & Cadima, 2016) . Leave-one-species-out loading agreement ranges: PC1 0.359 to 0.997 ; PC2 0.291 to 0.930 . Lower-range values indicate sensitivity that should be reported transparently in interpretation.

## Integrated Conclusion
Across figures, the analysis suggests structured species-level OXPHOS confidence differences from convergent descriptive and inferential evidence. The strongest observed shifts in this dataset are concentrated in Cytochrome c oxidase polypeptide, NADH-ubiquinone oxidoreductase chain 4L, NADH dehydrogenase subunit 6 while comparatively weaker/conserved behavior appears in COX1; Cytochrome b . Genes with unavailable inferential status under current replicate constraints: none . Coherence is demonstrated by compatible organization across heatmap, correlation, and PCA diagnostics rather than isolated figure-specific effects. For dzilamensis, mixed-profile interpretation is defined specifically by higher-rank genes Cytochrome c oxidase polypeptide; NADH dehydrogenase subunit 6 , mid-rank genes ATP synthase protein 8; ATP synthase subunit a; COX1; NADH-ubiquinone oxidoreductase chain 4L , and lower-rank genes Complex III subunit 3; Cytochrome b; NADH-ubiquinone oxidoreductase chain 1 . The working review hypothesis is pathway- and gene-specific adaptation-linked differentiation rather than global up/down shifts across OXPHOS. These statements are supported by the formal evidence stack (Kruskal & Wallis, 1952; Benjamini & Hochberg, 1995; Spearman, 1904; Jolliffe & Cadima, 2016; Chavez-Solis et al., 2022; Chavez-Solis et al., 2020; Jurado-Rivera et al., 2017) .

## References (APA 7th)

- Abramson, J., Adler, J., Dunger, J., Evans, R., Green, T., Pritzel, A., Ronneberger, O., Willmore, L., Ballard, A. J., Bambrick, J., Bodenstein, S., et al. (2024). Accurate structure prediction of biomolecular interactions with AlphaFold 3. Nature, 630(8016), 493-500. https://doi.org/10.1038/s41586-024-07487-w
- Jumper, J., Evans, R., Pritzel, A., Green, T., Figurnov, M., Ronneberger, O., Tunyasuvunakool, K., Bates, R., Zidek, A., Potapenko, A., Bridgland, A., et al. (2021). Highly accurate protein structure prediction with AlphaFold. Nature, 596(7873), 583-589. https://doi.org/10.1038/s41586-021-03819-2
- Mariani, V., Biasini, M., Barbato, A., & Schwede, T. (2013). lDDT: A local superposition-free score for comparing protein structures and models using distance difference tests. Bioinformatics, 29(21), 2722-2728. https://doi.org/10.1093/bioinformatics/btt473
- Spearman, C. (1904). The proof and measurement of association between two things. The American Journal of Psychology, 15(1), 72-101. https://doi.org/10.2307/1412159
- Kruskal, W. H., & Wallis, W. A. (1952). Use of ranks in one-criterion variance analysis. Journal of the American Statistical Association, 47(260), 583-621. https://doi.org/10.1080/01621459.1952.10483441
- Benjamini, Y., & Hochberg, Y. (1995). Controlling the false discovery rate: A practical and powerful approach to multiple testing. Journal of the Royal Statistical Society: Series B, 57(1), 289-300. https://doi.org/10.1111/j.2517-6161.1995.tb02031.x
- Jolliffe, I. T., & Cadima, J. (2016). Principal component analysis: A review and recent developments. Philosophical Transactions of the Royal Society A, 374(2065), 20150202. https://doi.org/10.1098/rsta.2015.0202
- Chavez-Solis, E. M., Rodriguez-Canul, R., Simoes, N., Bal, S., Cristy, D. F., Bracken-Grissom, H. D., & Simith, D. J. (2022). Linking physiology and ecology in anchialine shrimps of the genus Typhlatya. Frontiers in Marine Science, 9, 892274. https://doi.org/10.3389/fmars.2022.892274
- Chavez-Solis, E. M., Solis, C., Simoes, N., Hernandez-Arana, H., Bracken-Grissom, H. D., & Iliffe, T. M. (2020). Distribution and niche partitioning in anchialine cave shrimps (Typhlatya). Scientific Reports, 10, 13252. https://doi.org/10.1038/s41598-020-69562-2
- Jurado-Rivera, J. A., Pons, J., Alvarez, F., Botello, A., Humphreys, W. F., Page, T. J., Iliffe, T. M., Willassen, E., Meland, K., Juan, C., & Jaume, D. (2017). Phylogeography and systematics of anchialine cave shrimps in Typhlatya. Scientific Reports, 7, 4928. https://doi.org/10.1038/s41598-017-03107-y
- National Center for Biotechnology Information. (n.d.). MT-ATP8 gene (Gene ID: 4509). NCBI Gene. Retrieved February 7, 2026, from https://www.ncbi.nlm.nih.gov/gene/4509
- National Center for Biotechnology Information. (n.d.). MT-ATP6 gene (Gene ID: 4508). NCBI Gene. Retrieved February 7, 2026, from https://www.ncbi.nlm.nih.gov/gene/4508
- National Center for Biotechnology Information. (n.d.). UQCRQ gene (Gene ID: 27089). NCBI Gene. Retrieved February 7, 2026, from https://www.ncbi.nlm.nih.gov/gene/27089
- National Center for Biotechnology Information. (n.d.). MT-CO1 gene (Gene ID: 4512). NCBI Gene. Retrieved February 7, 2026, from https://www.ncbi.nlm.nih.gov/gene/4512
- National Center for Biotechnology Information. (n.d.). MT-CYB gene (Gene ID: 4519). NCBI Gene. Retrieved February 7, 2026, from https://www.ncbi.nlm.nih.gov/gene/4519
- National Center for Biotechnology Information. (n.d.). MT-CO3 gene (Gene ID: 4514). NCBI Gene. Retrieved February 7, 2026, from https://www.ncbi.nlm.nih.gov/gene/4514
- National Center for Biotechnology Information. (n.d.). MT-ND6 gene (Gene ID: 4541). NCBI Gene. Retrieved February 7, 2026, from https://www.ncbi.nlm.nih.gov/gene/4541
- National Center for Biotechnology Information. (n.d.). MT-ND1 gene (Gene ID: 4535). NCBI Gene. Retrieved February 7, 2026, from https://www.ncbi.nlm.nih.gov/gene/4535
- National Center for Biotechnology Information. (n.d.). MT-ND4L gene (Gene ID: 4539). NCBI Gene. Retrieved February 7, 2026, from https://www.ncbi.nlm.nih.gov/gene/4539
