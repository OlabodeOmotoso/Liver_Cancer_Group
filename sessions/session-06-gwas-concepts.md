---
layout: default
title: "Session 6: Genetics and GWAS Concepts"
nav_order: 7
has_toc: true
---

# Session 6: Genetics and GWAS Concepts

**Nigerian Liver Cancer Molecular Research Group Training**  
**Olabode Omotoso** · olabodeomotoso@gmail.com  

December 13, 2026 

SNPs, allele frequency, genotypes, linkage disequilibrium, Hardy-Weinberg equilibrium, association testing, Manhattan and Q-Q plots, and why African genomic diversity matters for GWAS.

{: .important }
This session uses a fully simulated liver cancer genotype dataset. The genotype calls, marker identifiers, genomic positions, quality-control problems, relatedness patterns, genotype structure, and association signals are synthetic. The files are for training only and must not be interpreted as evidence about Nigerian populations or liver cancer genetics.

## Learning objectives

By the end of this session, participants should be able to:

1. Distinguish DNA, chromosomes, loci, alleles, genotypes, and SNPs.
2. Calculate allele and genotype frequencies from a small sample.
3. Explain minor allele frequency and why rare variants require larger samples.
4. Describe linkage disequilibrium using \(D'\) and \(r^2\).
5. Calculate Hardy-Weinberg expected genotype counts and interpret HWE as a diagnostic tool.
6. Explain the logic of case-control GWAS and an additive dosage model.
7. Interpret odds ratios, confidence intervals, P values, Manhattan plots, and Q-Q plots.
8. Explain multiple-testing correction and the difference between the conventional GWAS threshold and this training dataset's threshold.
9. Identify BED, BIM, and FAM files and describe what each contains.
10. Explain why African genomic diversity, LD patterns, representation, and population structure matter in GWAS.

## Our class plan

| Time | Activity |
|---|---|
| 0-10 min | Opening question and genetics vocabulary |
| 10-30 min | SNPs, genotypes, allele frequency, and MAF |
| 30-45 min | Linkage disequilibrium and tag SNPs |
| 45-60 min | Hardy-Weinberg equilibrium worked example |
| 60-70 min | Questions |
| 70-95 min | From one SNP test to a GWAS |
| 95-115 min | Odds ratios, P values, multiple testing, Manhattan and Q-Q plots |
| 115-135 min | Why African genomic diversity matters |
| 135-155 min | Inspect the Session 7 BED/BIM/FAM files without filtering |
| 155-170 min | Group interpretation exercise |
| 170-180 min | Knowledge check and Session 7 preview |

## 1. From DNA to genetic variation

A human genome is organized into chromosomes. A **locus** is a genomic position or region. An **allele** is one version of a DNA sequence at that locus. A **genotype** is the pair of alleles carried by a diploid individual at an autosomal locus.

For an A/G SNP, possible autosomal genotypes are:

- **AA**: zero copies of G
- **AG**: one copy of G
- **GG**: two copies of G

A SNP is a single genomic position at which different alleles occur in a population. “Reference,” “alternate,” “major,” “minor,” “effect,” and “non-effect” allele are not interchangeable terms. The effect allele is defined by the statistical model and must always be reported.

### Quick activity

For the genotypes `AA, AG, GG, AG, AA`,:

1. How many people are present?
2. How many total allele copies are present?
3. How many A and G alleles are present?
4. What is the G allele frequency?

**Answer:** 5 people, 10 allele copies, A = 6, G = 4, and frequency(G) = 4/10 = 0.40.

## 2. Allele frequency, genotype frequency, and MAF

For \(N\) diploid people with counts \(n_{AA}\), \(n_{Aa}\), and \(n_{aa}\):

\[
\text{frequency}(a)=\frac{2n_{aa}+n_{Aa}}{2N}
\]

The **minor allele frequency (MAF)** is the frequency of the less common allele in the analyzed dataset. MAF ranges from 0 to 0.5. The minor allele can differ across populations, cohorts, or data releases.

Why MAF matters:

- Very rare alleles produce few minor-allele carriers.
- Small carrier counts reduce power and can destabilize estimates.
- Genotyping error can have a proportionally larger effect on rare variants.
- A MAF threshold is a study design and analysis decision, not a biological law.

## 3. Hardy-Weinberg equilibrium

If allele frequencies are \(p\) and \(q=1-p\), HWE predicts:

\[
P(AA)=p^2,\quad P(Aa)=2pq,\quad P(aa)=q^2
\]

![Hardy-Weinberg genotype expectations](assets/images/hwe_expectations.png)

### Worked example

Suppose \(N=200\) and the minor allele frequency is \(q=0.20\), so \(p=0.80\).

- Expected AA: \(p^2N=0.64\times200=128\)
- Expected Aa: \(2pqN=0.32\times200=64\)
- Expected aa: \(q^2N=0.04\times200=8\)

HWE is commonly assessed in controls for a case-control GWAS. A strong departure may reflect genotyping problems, population structure, non-random mating, selection, inbreeding, or chance. HWE is a diagnostic signal requiring investigation, not automatic proof that a SNP is invalid.

## 4. Linkage disequilibrium

**Linkage disequilibrium (LD)** is the non-random association of alleles at different loci. Nearby variants are often correlated because recombination has not completely separated them.

- \(r^2\) measures correlation and is especially useful for tagging and power.
- \(D'\) describes historical recombination relative to the maximum possible disequilibrium.
- A tag SNP may represent information from several correlated SNPs.
- An associated SNP is not automatically causal; the causal variant may be correlated with it.

![Illustrative linkage disequilibrium heatmap](assets/images/ld_heatmap.png)

African populations generally contain greater genomic diversity and, on average, shorter LD blocks than many non-African populations. Shorter LD can improve fine-mapping resolution, but arrays and reference panels that inadequately represent African variation can reduce variant coverage and imputation quality.

## 5. What is a GWAS?

A genome-wide association study tests variants across the genome for association with a phenotype.

For a binary phenotype such as case versus control, a common model is logistic regression:

\[
\log\left(\frac{P(Y=1)}{1-P(Y=1)}\right)=\beta_0+\beta_GG+\beta_1X_1+\cdots+\beta_kX_k
\]

Here, \(G\) is often coded 0, 1, or 2 copies of the effect allele. Then \(e^{\beta_G}\) is the per-effect-allele odds ratio under an additive model.

A typical GWAS workflow is:

1. Define participants and phenotype.
2. Inspect sample and variant data.
3. Perform sample and variant quality control.
4. Evaluate relatedness and population structure.
5. Impute untyped variants when appropriate.
6. Fit an association model for each variant.
7. Evaluate systematic bias and multiple testing.
8. Replicate and functionally investigate credible findings.

Session 6 explains the logic. Session 7 begins practical inspection and quality control. Sessions 8 and 9 focus on population structure. Session 10 runs a GWAS. Session 11 visualizes the results.

## 6. Interpreting association statistics

### Odds ratio

- OR = 1: no estimated association.
- OR > 1: higher estimated odds per modeled allele.
- OR < 1: lower estimated odds per modeled allele.

Always report the effect allele, comparison, model, confidence interval, sample size, and covariates.

### Confidence interval

A 95% confidence interval describes the range of effect sizes compatible with the data and model under repeated-sampling assumptions. A wide interval signals limited precision.

### P value

A P value measures how incompatible the observed test statistic is with the null model. It is not the probability that the hypothesis is true, the probability that the result will replicate, or the magnitude of the effect.

## 7. Multiple testing

Testing many variants creates many opportunities for small P values by chance.

The Bonferroni threshold is:

\[
\alpha_{adjusted}=\frac{0.05}{M}
\]

For the 10,000-marker training dataset:

\[
\frac{0.05}{10,000}=5\times10^{-6}
\]

The conventional threshold often used for common-variant GWAS is \(5\times10^{-8}\). For this class, use \(5\times10^{-6}\) only as the teaching Bonferroni threshold for 10,000 tests. Do not describe it as the universal GWAS threshold.

## 8. Manhattan plots

A Manhattan plot places genomic position on the x-axis and \(-\log_{10}(P)\) on the y-axis. A smaller P value appears higher on the plot.

![Illustrative Manhattan plot](assets/images/manhattan_concept.png)

Read a Manhattan plot by asking:

1. Which chromosome contains the peak?
2. Does the peak cross the chosen threshold?
3. Is the peak supported by nearby correlated SNPs or only one isolated marker?
4. Were quality control and population-structure adjustment adequate?
5. What are the effect allele, odds ratio, confidence interval, and allele frequency?

A high point is a statistical signal, not proof of causality or clinical importance.

## 9. Q-Q plots

A Q-Q plot compares observed P values with those expected under the null hypothesis.

![Illustrative Q-Q plot](assets/images/qq_concept.png)

- Most points near the diagonal: broadly consistent with the null expectation.
- Broad early upward deviation: possible confounding, technical artifacts, relatedness, or widespread polygenicity.
- Deviation mainly at the extreme tail: may indicate a limited number of association signals.

Genomic inflation should not be diagnosed from appearance alone. Review the analysis model, covariates, relatedness, ancestry structure, and genomic-control metrics.

## 10. Population structure and confounding

If allele frequencies and disease prevalence differ across subgroups, a SNP can appear associated with disease because group membership is associated with both genotype and phenotype.

Common safeguards include:

- careful study design and harmonized phenotype definitions;
- principal components as covariates;
- relatedness-aware or mixed models when needed;
- cohort-specific analysis followed by meta-analysis;
- sensitivity analyses;
- ancestry-diverse replication.

Principal components summarize major axes of genetic variation. PCs are statistical summaries, not automatically ethnic identities, nationalities, or discrete biological races.

## 11. Why African genomic diversity matters

African genomics matters to GWAS because:

1. Human genetic diversity is greatest in Africa.
2. Allele frequencies can differ substantially within and between African populations.
3. Shorter average LD can improve localization of association signals.
4. Poor representation in discovery cohorts, genotyping arrays, and reference panels can reduce transferability and imputation accuracy.
5. “African ancestry” is not a single homogeneous category.
6. Ethical engagement, appropriate consent, governance, benefit sharing, and local research leadership are essential.

Avoid turning population labels into biological stereotypes. Interpret genetic structure in the context of sampling, geography, history, study design, and the limitations of available reference data.

## 12. Preview the Session 7 files

### Get the files
# Create data directory
mkdir -p Session_7/data
cd Session_7/data

# Download the PLINK files we will use for Session 7
wget https://raw.githubusercontent.com/OlabodeOmotoso/Liver_Cancer_Group/main/Session_7/data/Nigeria_HCC_training_raw.bed
wget https://raw.githubusercontent.com/OlabodeOmotoso/Liver_Cancer_Group/main/Session_7/data/Nigeria_HCC_training_raw.bim
wget https://raw.githubusercontent.com/OlabodeOmotoso/Liver_Cancer_Group/main/Session_7/data/Nigeria_HCC_training_raw.fam

# Download phenotype and covariate files
wget https://raw.githubusercontent.com/OlabodeOmotoso/Liver_Cancer_Group/main/Session_7/data/Nigeria_HCC_phenotype.tsv
wget https://raw.githubusercontent.com/OlabodeOmotoso/Liver_Cancer_Group/main/Session_7/data/Nigeria_HCC_covariates.tsv
wget https://raw.githubusercontent.com/OlabodeOmotoso/Liver_Cancer_Group/main/Session_7/data/data_dictionary.tsv

# Verify download
ls -lh


The three PLINK files must share the same prefix:

```text
Nigeria_HCC_training_raw.bed
Nigeria_HCC_training_raw.bim
Nigeria_HCC_training_raw.fam
```

### What each file contains

| File | Type | Main content |
|---|---|---|
| BED | Binary | Genotype calls for samples and markers |
| BIM | Text | One row per marker: chromosome, SNP ID, genetic distance, base-pair position, allele 1, allele 2 |
| FAM | Text | One row per participant: FID, IID, father, mother, sex, phenotype |

### Information about the dataset

- 1,000 synthetic participants
- 10,000 synthetic markers
- 9,600 autosomal markers
- 400 chromosome-X markers
- 504 participants coded 1 and 496 coded 2 in the FAM sex field
- 914 controls coded 1 and 86 cases coded 2 in the FAM phenotype field
- Synthetic marker IDs begin with `trainSNP_`

### Safe inspection only

In the terminal inside the Session 7 folder:

```bash
ls -lh data/Nigeria_HCC_training_raw.*
head -n 5 data/Nigeria_HCC_training_raw.fam
head -n 5 data/Nigeria_HCC_training_raw.bim
wc -l data/Nigeria_HCC_training_raw.fam data/Nigeria_HCC_training_raw.bim
```

Expected line counts:

```text
1000 data/Nigeria_HCC_training_raw.fam
10000 data/Nigeria_HCC_training_raw.bim
```

Do not open the BED file with `head` or a text editor. BED is a binary file. Do not apply filters in Session 6. Session 7 will use PLINK to read the files, calculate QC metrics, and create filtered datasets.

### Read the first FAM row

```text
NLCG0001 NLCG0001 0 0 1 1
```

Interpretation:

- FID: `NLCG0001`
- IID: `NLCG0001`
- Father: `0`
- Mother: `0`
- Sex code: `1`
- Phenotype code: `1` (control)

### Read the first BIM row

```text
1 trainSNP_00001 0 100000 A G
```

Interpretation:

- Chromosome: 1
- Marker ID: `trainSNP_00001`
- Genetic distance: 0
- Base-pair position: 100000
- Alleles: A and G

The BIM allele columns do not, by themselves, tell students which allele will be the effect allele in a later association output.

## 13. Group exercise: interpret a hypothetical GWAS result

Suppose an additive logistic regression reports:

```text
Effect allele = G
OR = 1.60
95% CI = 1.20 to 2.13
P = 8.0 × 10^-7
MAF = 0.22
```

Discuss:

1. What does OR = 1.60 mean under the additive model?
2. Does the confidence interval include 1?
3. Does the marker pass the class threshold of \(5\times10^{-6}\)?
4. Does this prove that G causes liver cancer?
5. What information must be checked before interpreting the result?

**Answer:** Each additional G allele is associated with 1.60 times the estimated odds under the fitted model. The CI excludes 1 and the P value passes the class threshold. The result does not establish causality. Check QC, allele coding, sample size, case-control balance, relatedness, population structure, covariates, nearby LD support, replication, and biological follow-up.

## 14. Knowledge check

1. What is the difference between an allele and a genotype?
2. Why are there \(2N\) autosomal allele copies in \(N\) diploid people?
3. What does MAF = 0.05 mean?
4. What does \(r^2\) describe in an LD context?
5. For \(p=0.7\) and \(q=0.3\), what are the HWE genotype proportions?
6. Why are HWE tests often examined in controls?
7. What does an OR below 1 mean?
8. Why is multiple-testing correction required in GWAS?
9. Why does a Manhattan peak not identify a causal variant by itself?
10. What information is stored in BED, BIM, and FAM files?

<details markdown="1">
<summary>Show answers</summary>

1. An allele is one sequence version; a genotype is the pair of alleles carried at an autosomal locus.
2. Each diploid person contributes two autosomal allele copies.
3. The less common allele has frequency 5% in that analyzed dataset.
4. Squared correlation between allele counts at two variants.
5. 0.49, 0.42, and 0.09.
6. A true disease association can itself create departure among cases; controls are commonly used to detect technical or population problems.
7. Lower estimated odds per modeled effect allele, relative to the stated reference.
8. Thousands or millions of tests produce small P values by chance.
9. Nearby correlated variants may generate the same regional signal.
10. BED stores binary genotypes, BIM stores marker information, and FAM stores participant and phenotype fields.

</details>

## 15. Before Session 7

Participants should:

1. Confirm Ubuntu in WSL opens correctly.
2. Open the repository in Visual Studio Code connected to WSL.
3. Complete the Session 7 installation instructions.
4. Run `./check_setup.sh` and confirm `READY FOR SESSION 7`.
5. Bring the Session 6 vocabulary and file-format knowledge to the practical.

