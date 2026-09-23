# SNP Intensity Data Tools: Reproducible SNP-Array Processing, Quality Control and CNV Analysis

**Author:** Martineau Jean-Louis  
**Workflow engine:** Snakemake  
**Primary CNV caller:** PennCNV  
**Primary data type:** Illumina SNP-array intensity data  
**Platform:** Linux

---

## Overview

SNP-array data remain valuable for investigating genomic variation, including copy-number variants (CNVs). However, transforming raw intensity data into analysis-ready results often requires several independent software packages, file-format conversions, quality-control procedures, reference resources, and computational dependencies.

For researchers without dedicated computational bioinformatics support, assembling and maintaining these components can represent a substantial barrier between obtaining genomic data and answering the biological question that motivated the study.

**SNP Intensity Data Tools** is a Snakemake-based workflow designed to provide a reproducible and accessible path from raw Illumina SNP-array intensity data to quality-controlled outputs and CNV detection.

The workflow integrates IDAT processing, genotype and intensity-data conversion, extraction of B Allele Frequency (BAF) and Log R Ratio (LRR), probe- and sample-level quality control, Population Frequency of B Allele (PFB) estimation, standardized per-sample intensity files, PennCNV-compatible input preparation, sample-level CNV detection, aggregation, and visualization.

Rather than introducing a new CNV-calling algorithm, the project addresses the practical challenge of connecting established analytical components into a coherent computational framework.

> **The aim is not to remove scientific judgment from genomic analysis. It is to remove unnecessary computational friction.**

---

## Contents

1. [Introduction](#1-introduction)
2. [Design Principles](#2-design-principles)
3. [Software Architecture](#3-software-architecture)
4. [SNP-Array Intensity Processing](#4-snp-array-intensity-processing)
5. [Quality Control and Sample Preparation](#5-quality-control-and-sample-preparation)
6. [Integrated CNV Analysis](#6-integrated-cnv-analysis)
7. [Output Organization](#7-output-organization)
8. [Running the Pipeline](#8-running-the-pipeline)
9. [Results and Demonstration](#9-results-and-demonstration)
10. [Discussion and Limitations](#10-discussion-and-limitations)
11. [Future Development](#11-future-development)
12. [Software Availability](#12-software-availability)
13. [Citation](#13-citation)
14. [References](#14-references)

---

# 1. Introduction

The increasing availability of genomic data has created opportunities for research groups well beyond laboratories traditionally specialized in computational genomics. Access to genomic data, however, does not necessarily imply access to the computational infrastructure or expertise required to transform those data into biologically interpretable results.

A researcher may begin with an appropriate genomic dataset, a clearly defined biological question, and established analytical methods, yet still encounter a considerable technical barrier before reaching the analytical stage of interest. Software installation, dependency management, command-line execution, file-format conversion, reference preparation, quality control, intermediate-file organization, and computing-resource management can collectively become a substantial component of a project.

The challenge is therefore not always the absence of suitable analytical methods. In many cases, mature and extensively used methods already exist. The practical difficulty lies in connecting them into an analysis path that can be executed reliably, inspected, reproduced, and scaled to multiple samples.

Copy-number variation analysis from SNP-array intensity data illustrates this problem particularly well. Illumina SNP arrays generate raw intensity measurements that require several processing stages before CNV analysis can be performed.

Among the derived measurements, **B Allele Frequency (BAF)** and **Log R Ratio (LRR)** provide complementary information about allelic composition and total signal intensity and form an important basis for SNP-array CNV detection.

PennCNV integrates SNP-array intensity information with additional genomic information using a hidden Markov model to infer copy-number states. However, CNV calling represents only one component of the complete analytical path. Data preparation, format transformation, quality control, population allele-frequency estimation, sample organization, result aggregation, and visualization must still be coordinated.

**SNP Intensity Data Tools** was developed to coordinate these operations within a reproducible Snakemake workflow. The project does not attempt to replace established CNV algorithms. Instead, it addresses the engineering and workflow layer surrounding those algorithms.

---

# 2. Design Principles

SNP Intensity Data Tools was developed around four principal considerations: **accessibility, reproducibility, transparency, and scalability**.

### Accessibility

The workflow reduces the number of independent computational operations that users must manually coordinate. Accessibility does not mean eliminating the underlying analytical complexity. Instead, repetitive and reproducible computational operations are delegated to the workflow.

### Reproducibility

Analytical dependencies and project parameters are encoded within the workflow and configuration. The objective is to replace undocumented sequences of commands with a computational process that can be executed again under defined conditions.

### Transparency

Simplified execution should not produce an analytical black box. Intermediate intensity data, QC statistics, logs, per-sample files, CNV calls, and summary outputs remain accessible for inspection.

### Scalability

Computationally independent operations can be scheduled concurrently when resources permit. Sample-level CNV analysis is a particularly important example because individual samples can be processed independently after common resources have been prepared.

## Execution Philosophy

> ### One pipeline. One command. Clear outputs.

This statement describes the execution model rather than suggesting that genomic analysis itself is a one-step process. The individual algorithms remain distinct; their coordination is automated.

---

# 3. Software Architecture

SNP Intensity Data Tools separates project configuration, workflow orchestration, processing rules, analytical scripts, external bioinformatics tools, genomic reference resources, and generated results.

The main Snakemake workflow defines relationships between processing stages. Project-specific values, including input locations, reference resources, runtime options, QC parameters, and CNV parameters, are maintained through configuration rather than repeatedly embedded within analytical code.

This separation allows the same workflow logic to be reused across projects while preserving project-specific settings.

<div align="center">
<img src="images/Figure_1_Software_Architecture.png" height= "50%" width="50%">
</div>

**Figure 1.** Modular architecture of SNP Intensity Data Tools. Project configuration controls the Snakemake workflow, which coordinates processing modules, analytical scripts, external bioinformatics tools, reference resources, and generated outputs.

## Dependency-Aware Execution

The workflow is orchestrated using **Snakemake**. Rather than simply executing a predetermined sequence of commands, Snakemake describes relationships between required inputs and expected outputs.

The workflow engine can therefore determine which operations are required to generate the requested results. Completed stages can be retained, interrupted analyses can be resumed, unnecessary recomputation can be reduced, dependencies remain explicit, and independent jobs can be identified for parallel execution.

---

# 4. SNP-Array Intensity Processing

The first major component transforms raw Illumina SNP-array intensity data into accessible measurements suitable for QC and CNV analysis.

The principal processing path is:

**IDAT → GTC → tabular intensity data → QC → per-sample data → CNV analysis**

<div align="center">
<img src="images/Figure_2_End_to_End_Workflow.png" height= "50%" width="50%">
</div>

**Figure 2.** End-to-end processing implemented by SNP Intensity Data Tools. Raw Illumina IDAT intensity data are converted and processed to obtain genotype and intensity measurements. Quality control is performed before sample-specific files are prepared for CNV detection, aggregation, and visualization.

## 4.1 IDAT to GTC Conversion

Raw Illumina IDAT files contain array intensity information. The first conversion stage generates GTC files using the Illumina array-processing components integrated into the workflow.

The workflow manages the relationship between input IDAT data, array resources, and generated GTC files, reducing the need to manually repeat conversion procedures for each project.

## 4.2 GTC to Tabular Data

GTC data are subsequently transformed into a representation suitable for downstream computational analysis. This stage integrates **bcftools** and the **gtc2vcf** plugin.

The resulting data expose information required for subsequent processing, including genomic positions, genotype calls, and intensity-derived measurements. Moving from vendor-oriented binary formats toward accessible tabular information creates a useful boundary between array preprocessing and custom analytical stages.

## 4.3 BAF and LRR

### B Allele Frequency

BAF describes the relative contribution of the B allele to the observed signal. In normally behaving diploid regions, BAF values generally form clusters corresponding to expected genotype states. Changes in these patterns can provide evidence of altered allelic composition.

### Log R Ratio

LRR measures normalized total signal intensity relative to the expected signal. Changes in DNA copy number can therefore produce characteristic shifts in LRR.

BAF and LRR provide complementary information and are used together during downstream CNV analysis.

---

# 5. Quality Control and Sample Preparation

Quality control is integrated directly into the processing workflow rather than being treated as an optional step after CNV calling. A computational pipeline completing without errors does not necessarily imply that the underlying genomic data are analytically reliable.

## 5.1 Probe-Level Quality Control

Probe-level QC summarizes genotyping performance across analyzed samples. The objective is to identify loci showing reduced reliability or unusual performance across the cohort.

Probe-level metrics are retained as explicit outputs so potentially problematic markers can be examined independently of downstream CNV calls.

## 5.2 Sample-Level Quality Control

Sample-level QC examines performance across loci for each individual sample. This provides an opportunity to identify globally poor-performing samples before downstream CNV interpretation.

## 5.3 Population Frequency of B Allele

PennCNV makes use of the **Population Frequency of B Allele (PFB)**. SNP Intensity Data Tools derives probe-level PFB information from processed cohort genotype data and prepares it for downstream CNV analysis.

Special handling is applied when no valid AA, AB, or BB genotype observations are available for a probe so that undefined genotype-frequency situations do not silently create malformed downstream data.

## 5.4 Per-Sample Intensity Data

Following cohort-level processing and QC, the workflow produces a separate analytical file for each sample. These files contain genomic position, genotype, BAF, LRR, and associated intensity measurements.

Creating standardized per-sample files provides a useful interface between initial array processing and downstream analytical modules. It also creates the natural unit used for parallel CNV analysis.

---

# 6. Integrated CNV Analysis

PennCNV is currently used as the primary CNV-detection engine within SNP Intensity Data Tools. PennCNV implements a hidden Markov model designed for high-resolution copy-number variation detection using SNP genotyping data.

The workflow automatically prepares the required information from upstream processing stages.

<div align="center">
<img src="images/Figure_3_Integrated_CNV_Calling.png" height= "50%" width="50%">
</div>

**Figure 3.** Integration of PennCNV within the workflow. Quality-controlled sample intensity measurements, cohort-derived PFB information, and required PennCNV model resources are connected to the CNV-calling stage. Sample-specific CNV results and execution logs are retained for downstream analysis.

## 6.1 Workflow Integration

Without workflow integration, CNV analysis may require users to manually locate each sample, transform intensity data, construct caller-compatible files, identify reference resources, execute the caller separately for each sample, organize outputs, combine results, and reconnect candidate events to the original intensity measurements.

These operations are computationally repetitive. SNP Intensity Data Tools moves these relationships into the workflow so they can be executed consistently.

PennCNV remains responsible for CNV inference. The workflow is responsible for delivering appropriately structured inputs and organizing resulting outputs.

## 6.2 Sample-Level Parallelization

Once common resources have been generated, individual samples can be analyzed independently. This provides an important opportunity for parallel computation.

<div align="center">
<img src="images/Figure_4_Sample_Level_Parallelization.png" height= "50%" width="50%">
</div>

**Figure 4.** Sample-level parallelization. After common resources have been prepared, individual samples can be distributed across independent PennCNV jobs. Completed calls are subsequently combined during cohort-level aggregation.

For a cohort containing multiple samples, Snakemake can schedule several independent CNV jobs concurrently according to the computational resources provided to the workflow.

This architecture avoids requiring all samples to be processed sequentially and provides a foundation for future execution on larger high-performance computing environments.

## 6.3 CNV Aggregation

Individual sample-level CNV calls are consolidated after execution. The resulting cohort-level representation provides a common location for reviewing detected events and selecting candidate CNVs for further investigation.

## 6.4 CNV Visualization

Selected CNV events can be connected back to their underlying intensity measurements. The visualization component examines the genomic interval surrounding a CNV using BAF and LRR.

For a selected event, the displayed region can include probes upstream and downstream of reported CNV boundaries, providing additional genomic context. A reference line at **BAF = 0.5** assists visual interpretation of allelic patterns.

The objective is to allow the researcher to move from:

**CNV call → genomic interval → underlying intensity evidence**

rather than treating caller output as the final analytical endpoint.

---

# 7. Output Organization

One practical objective of SNP Intensity Data Tools is to make generated results easy to locate after workflow execution.

Outputs are organized around three principal analytical categories:

- **Quality Control:** probe-level and sample-level QC information, PFB data, and associated graphical summaries.
- **Per-Sample Data:** standardized intensity and genotype information for individual samples.
- **CNV Analysis:** PennCNV-compatible signals, individual calls, logs, aggregated summaries, and visualization outputs.

<div align="center">
<img src="images/Figure_5_Output_Organization.png" height= "50%" width="50%">
</div>

**Figure 5.** Organization of the principal analytical outputs. Results are grouped into quality-control information, processed sample-level data, and CNV-analysis products.

Intermediate information remains available for traceability while the main analytical products remain readily identifiable.

---

# 8. Running the Pipeline

## 8.1 Clone the Repository

```bash
git clone https://github.com/MartineauJeanLouis/SNP_intensity_data_tools.git
cd SNP_intensity_data_tools
```

## 8.2 Configure the Analysis

Project-specific settings are defined through the workflow configuration. These settings describe information such as project name, input-data location, resource location, output location, reference genome, runtime options, QC parameters, and CNV-calling parameters.

Configuration-driven execution separates analytical parameters from workflow implementation.

## 8.3 Inspect the Workflow

Before running a new analysis, Snakemake can be used to inspect the planned workflow:

```bash
snakemake --dry-run
```

A dry run allows users to inspect the jobs Snakemake intends to execute without performing the analysis.

## 8.4 Execute

The workflow can then be initiated using the desired computational resources:

```bash
snakemake --cores <NUMBER_OF_CORES>
```

Snakemake determines which workflow stages are required and schedules them according to their dependencies.

---

# 9. Results and Demonstration

## 9.1 Workflow Orchestration

A representative execution of SNP Intensity Data Tools is shown below. The workflow is launched through Snakemake, which first resolves the dependencies between the requested outputs and the processing rules required to generate them.

In this example, the workflow is executed with five available CPU cores. Snakemake constructs the directed acyclic graph (DAG) of required jobs, identifies the processing stages that must be executed, and allocates the available computational resources according to rule dependencies and thread requirements.

The execution plan shown here includes the principal stages of the pipeline: toolchain preparation, reference and input-data preparation, IDAT-to-GTC conversion, GTC-to-TSV conversion, parsing and quality control, extraction of samples for CNV analysis, construction of the PennCNV PFB resource, aggregation of CNV calls, and generation of CNV visualizations.

This orchestration layer is central to the workflow design. Instead of requiring the user to manually execute and coordinate each processing step, Snakemake determines their execution order from the dependencies defined within the workflow.

<div align="center">
<img src="images/Figure_6_Snakemake_Workflow_Orchestration.png" height= "70%" width="70%">
</div>

**Figure 6. Snakemake orchestration of the SNP Intensity Data Tools workflow.** Representative workflow execution using five available CPU cores. Snakemake constructs the DAG of required jobs and identifies the processing rules needed to generate the requested outputs. The displayed execution plan includes environment and reference preparation, IDAT-to-GTC conversion, GTC-to-TSV conversion, parsing and quality control, CNV sample extraction, PennCNV PFB generation, CNV aggregation, and visualization. Independent operations can subsequently be scheduled according to workflow dependencies and available computational resources.

## 9.2 Genotyping Quality Control

Quality control is performed at both the probe and sample levels before downstream interpretation of CNV results. These complementary measurements evaluate whether genomic loci are represented by reliable genotype information and whether individual samples contain sufficient high-quality genotype data for subsequent analysis.

### Probe-Level Call Rate

The probe call rate measures the proportion of analyzed samples for which a valid genotype call is available at each SNP-array probe. Probes are sorted by call rate in Figure 7A to provide a global view of probe performance across the dataset.

Most probes in this dataset show call rates approaching 1.0, indicating that genotype information is successfully recovered across nearly all analyzed samples. A comparatively small subset of probes shows reduced call rates.

Probe-level performance is particularly relevant to CNV analysis because CNV inference depends on the availability and quality of informative markers across a genomic interval. Regions containing poorly performing probes may provide less reliable evidence for evaluating copy-number changes. Probe call rate therefore provides an important QC measure for assessing the marker information available to support CNV interpretation at a given locus.

<div align="center">
<img src="images/Figure_7A_Probe_Call_Rate.png" height= "70%" width="70%">
</div>

**Figure 7A. Probe-level genotype call rate across the SNP array.** Probes are ordered by increasing call rate. The majority of probes show call rates close to 1.0, while a relatively small subset displays reduced genotype-call completeness. Probe-level call rate provides a measure of marker reliability across the analyzed samples and helps identify genomic markers that may provide weaker support for downstream CNV analysis.

### Sample-Level Genotyping Success Rate

Probe-level QC evaluates individual markers, whereas sample-level genotyping success rate evaluates the overall quality of each analyzed sample.

For each sample, the genotyping success rate represents the proportion of SNP-array probes for which a valid genotype call was obtained. Low values can indicate reduced overall array performance or data quality and may consequently reduce confidence in downstream analyses that depend on BAF, LRR, and genotype information.

Figure 7B shows the sorted genotyping success rates for the analyzed samples. All samples represented in this execution exhibit high overall genotyping success, with rates above approximately 99.5%. The relatively narrow distribution also indicates broadly consistent genotyping performance across the analyzed samples.

This sample-level QC step is important before CNV analysis because poor overall genotyping performance can affect the availability and reliability of the intensity and allelic information used for CNV detection. Samples showing unusually low success rates can therefore be identified for additional inspection before their CNV calls are interpreted.

<div align="center">
<img src="images/Figure_7B_Sample_Genotyping_Success_Rate.png" height= "70%" width="70%">
</div>

**Figure 7B. Sample-level genotyping success rate.** Samples are ordered by increasing genotyping success rate, representing the proportion of SNP-array probes successfully genotyped within each sample. In this execution, all displayed samples show high genotyping success rates, exceeding approximately 99.5%, with limited variation across the cohort. This metric provides a global assessment of sample-level genotyping completeness before downstream CNV interpretation.

## 9.3 Sample-Level CNV Detection and Signal Visualization

Following intensity-data processing, quality control, PFB preparation, and generation of PennCNV-compatible sample files, the workflow performs CNV detection independently for each eligible sample.

Figure 8A shows representative raw PennCNV output generated for one sample by SNP Intensity Data Tools. Each reported event contains the genomic interval of the predicted CNV together with information used to characterize the call, including chromosome coordinates, number of supporting SNP-array probes (`numsnp`), event length, inferred copy-number state, boundary probes, and PennCNV confidence score.

Although this raw output provides the information required for computational processing and downstream filtering, text-based CNV calls can be difficult to interpret directly. For this reason, SNP Intensity Data Tools reconnects selected CNV calls to the underlying Log R Ratio (LRR) and B Allele Frequency (BAF) measurements.

Figures 8B and 8C illustrate this relationship for representative deletion and duplication calls. The CNV interval is delimited by vertical dashed lines, probes located within the called interval are highlighted, and surrounding probes provide local genomic context.

![Figure 8A — Representative Raw CNV Calls](images/Figure_8A_Raw_CNV_Calls.png)

**Figure 8A. Representative raw sample-level CNV calls generated by the workflow.** PennCNV output for an analyzed SNP-array sample showing predicted CNV intervals across multiple chromosomes. Each event reports genomic coordinates, number of supporting probes (`numsnp`), CNV length, inferred copy-number state, source intensity file, boundary SNPs, and confidence score. Both predicted copy-number losses (`cn=1`) and gains (`cn=3`) are represented in the output.

### Visualization of a Representative Deletion

A representative deletion call is shown in Figure 8B. Within the CNV boundaries, the LRR values show a pronounced downward shift relative to surrounding probes, indicating reduced total signal intensity.

The corresponding BAF profile also changes within the interval. The normal heterozygous cluster around BAF = 0.5 is depleted, while probes are predominantly distributed toward the homozygous BAF states near 0 and 1. Together, these LRR and BAF patterns provide signal-level evidence consistent with the copy-number loss reported by PennCNV.

<div align="center">
<img src="images/Figure_8B_CNV_Deletion.png" height= "70%" width="70%">
</div>

**Figure 8B. Signal-level visualization of a representative CNV deletion.** LRR (upper panel) and BAF (lower panel) are shown across the genomic region surrounding a PennCNV deletion call on chromosome 6. Vertical dashed lines indicate the reported CNV boundaries, and probes within the called interval are highlighted in red. The interval exhibits a downward shift in LRR together with depletion of the heterozygous BAF cluster near 0.5, producing a signal pattern consistent with copy-number loss. Flanking probes are displayed to provide genomic context outside the called interval.

### Visualization of a Representative Duplication

Figure 8C shows a representative duplication call. In contrast to the deletion, probes within this interval exhibit an upward shift in LRR, reflecting increased total signal intensity relative to the surrounding genomic region.

The BAF profile also changes substantially within the CNV boundaries. In addition to the homozygous clusters near 0 and 1, intermediate allelic clusters appear around the expected one-third and two-thirds BAF positions. This altered allelic distribution, together with the increased LRR signal, provides a characteristic pattern consistent with increased copy number.

<div align="center">
<img src="images/Figure_8C_CNV_Duplication.png" height= "70%" width="70%">
</div>

**Figure 8C. Signal-level visualization of a representative CNV duplication.** LRR (upper panel) and BAF (lower panel) are shown across a PennCNV duplication call on chromosome 15. Probes within the CNV boundaries are highlighted in red and the reported boundaries are indicated by vertical dashed lines. The interval shows increased LRR together with additional intermediate BAF clusters approximately corresponding to one-third and two-thirds allele fractions, producing a signal pattern consistent with copy-number gain. Surrounding probes provide a local reference for comparison.

### From CNV Call to Interpretable Signal

Figures 8A–C illustrate two complementary levels of CNV output provided by the workflow. The raw PennCNV results preserve the complete machine-readable description of each predicted event, while the LRR and BAF visualizations allow selected calls to be examined directly against the underlying SNP-array intensity measurements.

This connection is important because a CNV call should not be interpreted solely from its genomic coordinates or confidence score. Probe support, LRR displacement, BAF distribution, local genomic context, and overall sample quality all contribute to interpretation.

The visualization stage therefore provides a direct path from:

**raw CNV call → genomic interval → LRR/BAF signal → scientific interpretation**

The examples shown here demonstrate that SNP Intensity Data Tools not only generates sample-level CNV predictions but also preserves and exposes the intensity evidence required to inspect those predictions.

---

# 10. Discussion and Limitations

## 10.1 Why This Workflow Exists

Genomic research increasingly depends on sophisticated computational methods, but not every research group has dedicated personnel available to construct, integrate, troubleshoot, and maintain complex bioinformatics workflows.

The data may be available, analytical methods may already be published, and the biological question may be well defined, yet substantial computational work can still be required before these components are connected.

SNP Intensity Data Tools addresses this **integration layer**.

## 10.2 What the Workflow Does — and Does Not Do

The contribution of SNP Intensity Data Tools should be distinguished from that of a new CNV-detection algorithm.

PennCNV remains responsible for statistical inference of copy-number states. Snakemake remains responsible for dependency-aware workflow execution. Array-conversion utilities retain their specialized roles.

**SNP Intensity Data Tools connects these components into a coherent analytical system.**

Reproducibility, integration, scalability, accessibility, and reduction of repetitive manual processing are important computational challenges even when the underlying scientific algorithms already exist.

## 10.3 Transparency Rather Than a Black Box

There is an important distinction between simplifying an analysis and hiding it.

SNP Intensity Data Tools attempts to simplify **execution** while retaining **analytical transparency**. Users can inspect QC metrics, sample-level intensity data, PFB values, CNV calls, execution logs, configuration parameters, and graphical outputs.

This allows researchers with different levels of computational expertise to interact with the workflow at different depths.

## 10.4 Current Limitations

The current workflow is focused on Illumina SNP-array intensity data and should not be interpreted as a general CNV workflow for sequencing technologies.

CNV detection currently relies primarily on PennCNV, so the workflow inherits assumptions and limitations associated with that caller.

The present implementation has primarily been developed around an **hg19-oriented analytical path**. Alternative genome assemblies require appropriate compatible resources and validation.

Cohort-derived PFB estimates depend on the composition and quality of analyzed samples. Small or unusual cohorts may therefore require additional consideration.

Sample-level CNV analysis provides an important source of parallelism, but additional workflow stages may benefit from further computational optimization.

Finally, automated execution cannot replace scientific interpretation. CNV calls must still be evaluated in relation to data quality, array characteristics, cohort design, biological plausibility, study objectives, and appropriate validation strategies.

---

# 11. Future Development

The present implementation represents the first stage of a broader workflow architecture.

## 11.1 Increased Parallelization

One development priority is to extend parallel execution beyond sample-level CNV calling. Potential areas include array-data conversion, intensity processing, QC calculations, sample-file generation, result aggregation, and visualization.

Improved memory management and chunk-based processing may also become increasingly important as cohort size and array density increase.

## 11.2 Multi-Caller CNV Architecture

A major planned direction is the integration of additional CNV callers.

Different algorithms use different statistical assumptions and may identify different sets of candidate events. Rather than permanently coupling the workflow to a single CNV method, the longer-term architecture is intended to support several callers from a standardized upstream intensity representation.

<div align="center">
<img src="images/Figure_9_Future_Multi_Caller_Architecture.png" height= "50%" width="50%">
</div>

**Figure 9.** Proposed evolution toward a multi-caller CNV framework. A common quality-controlled SNP-array intensity representation could support PennCNV and additional CNV-detection algorithms. Caller-specific results could subsequently be harmonized for comparative, concordance, and consensus analyses.

Such an architecture could enable caller concordance analysis, method-specific comparisons, identification of recurrent events, standardized CNV representations, and eventual consensus-calling strategies.

## 11.3 Portability

Another development objective is improved portability. Potential directions include containerized execution, improved environment isolation, HPC deployment, cloud execution, and standardized reproducible environments.

The goal is to reduce differences between local workstations, institutional clusters, and other computational environments.

## 11.4 Testing and Benchmarking

As the software expands, additional automated testing will be important. Future development may include unit testing, integration testing, regression testing, continuous integration, benchmark datasets, and caller-comparison datasets.

Benchmarking will be particularly important before making quantitative claims about CNV sensitivity, specificity, runtime, or performance relative to alternative approaches.

## 11.5 Collaboration

SNP Intensity Data Tools is intended to evolve as an open scientific software project.

Potential areas for collaboration include integration of additional CNV algorithms, SNP-array platform validation, benchmark dataset development, workflow optimization, HPC implementation, containerization, visualization, comparative CNV analysis, and consensus-calling strategies.

Contributions that increase analytical capability while preserving a simple user-facing execution model are particularly encouraged.

---

# 12. Software Availability

**Project:** SNP Intensity Data Tools  
**Repository:** [MartineauJeanLouis/SNP_intensity_data_tools](https://github.com/MartineauJeanLouis/SNP_intensity_data_tools)  
**Author:** Martineau Jean-Louis  
**Workflow engine:** Snakemake  
**Primary CNV caller:** PennCNV  
**Primary data type:** Illumina SNP-array intensity data  
**Operating environment:** Linux  

The GitHub repository contains the workflow source code, configuration, supporting scripts, documentation, and release information.

---

# 13. Citation

If you use SNP Intensity Data Tools in research, please cite the archived software release associated with the version used for the analysis.

Users should also cite the original publications and software resources underlying the analytical components used in their analysis, particularly PennCNV and Snakemake.

---

# 14. References

1- Jean Louis Martineau. (2019). Python based parallel CNV calling prioritizing mpi4py usage and memory optimization (Version 1.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.3497400

2- Wang K, Li M, Hadley D, Liu R, Glessner J, Grant SFA, Hakonarson H, Bucan M. **PennCNV: an integrated hidden Markov model designed for high-resolution copy number variation detection in whole-genome SNP genotyping data.** *Genome Research*. 2007;17(11):1665–1674. doi:10.1101/gr.6861907.

3- Köster J, Rahmann S. **Snakemake—a scalable bioinformatics workflow engine.** *Bioinformatics*. 2012;28(19):2520–2522. doi:10.1093/bioinformatics/bts480.

4- Genovese G. **gtc2vcf — conversion of Illumina and Affymetrix microarray data using the bcftools plugin framework.**

5- Petr Danecek, James K Bonfield, Jennifer Liddle, John Marshall, Valeriu Ohan, Martin O Martin-Almeda, Andrew Weller, Bhupinder Singh, Shane McCarthy, Richard Durbin, Twelve years of SAMtools and BCFtools, GigaScience, Volume 10, Issue 2, February 2021, giab008, https://doi.org/10.1093/gigascience/giab008

6- Li, H., et al. (2009). The Sequence Alignment/Map format and SAMtools. Bioinformatics, 25(16), 2078–2079.

7- Bonfield JK, Marshall J, Danecek P, Li H, Ohan V, Whitwham A, Keane T, Davies RM, HTSlib: C library for reading/writing high-throughput sequencing data, GigaScience (2021) 10(2) giab007

8- Narasimhan V, Danecek P, Scally A, Xue Y, Tyler-Smith C, and Durbin R, BCFtools/RoH: a hidden Markov model approach for detecting autozygosity from next-generation sequencing data, Bioinformatics (2016) 32(11) 1749-51

9- Danecek P, McCarthy SA, HipSci Consortium, and Durbin R, A Method for Checking Genomic Integrity in Cultured Cell Lines from SNP Genotyping Data, PLoS One (2016) 11(5) e0155014

---

# Project Philosophy

> **Computers should manage reproducible computational operations. Researchers should remain responsible for scientific decisions.**

SNP Intensity Data Tools does not attempt to replace the expertise required to interpret genomic variation. Instead, it provides a reproducible computational foundation on which that expertise can operate.

As the project evolves, its central objective remains the same: **reduce unnecessary computational friction while preserving scientific transparency, reproducibility, and researcher control.**
