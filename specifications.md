# Aedes aegypti Transcriptomics Workflow

```mermaid
---
config:
    layout: elk
    elk:
        mergeEdges: false
        nodePlacementStrategy: BRANDES_KOEPF
    flowchart:
        nodeSpacing: 20
        rankSpacing: 30
        padding: 5
---
flowchart TD
    %% samples[/"samplesheet.csv<br>temperature, infection status,<br>life stage, replicate"/]
    %% genome[/"Ae. aegypti reference genome FASTA"/]
    %% gtf[/"Gene annotation GTF"/]
    %% immunelist[/"Curated immune gene list"/]
    funcdb[/"Functional annotation DB<br>(GO / KEGG)"/]

    %% REAR["REAR_AND_TREAT<br>Rear mosquitoes under different temperature and infection conditions"]
    %%COLLECT["COLLECT_SAMPLES<br>life stage, replicate"]
    %%EXTRACT["RNA_EXTRACTION_AND_QC"]
    %%SEQ["LIBRARY_PREP_AND_SEQUENCING"]
    %%READQC["READ_QC"]
    %%TRIM["READ_TRIMMING"]
    %%BUILD["BUILD_GENOME_INDEX"]
    %%ALIGN["ALIGN_READS"]
    %%SORT["SORT_AND_INDEX_BAM"]
    %%ALIGNQC["ALIGNMENT_QC"]
    %%MULTIQC["MULTIQC_REPORT"]
    %%QUANT["QUANTIFY_EXPRESSION"]
    %%MATRIX["COUNT_MATRIX"]
    %% NORM["NORMALIZATION"]
    PCA["PCA_AND_SAMPLE_CLUSTERING<br>(DESeq2)"]
    DETEMP["DE_TEMPERATURE<br>(DESeq2)"]
    DEIMM["DE_INFECTION_x_TEMP<br>(DESeq2)"]
    %% DESTAGE["DE_LIFE_STAGE"]
    %% adding in
    subgraph RNAPROCESSING["RNA_PROCESS"]
        direction LR
        COLLECT["COLLECT_SAMPLES"]
        SEQ["EXTRACT_AND_SEQUENCE<br>(Illumina paired-end reads)"]
        READQC["READ_QC<br>(FastQC)"]
        ALIGN["GENOME_ALIGN<br>(STAR)"]
        COUNT["GENE_COUNTS<br>(VERSE)"]
        COLLECT --> SEQ --> READQC --> ALIGN --> COUNT 
    end

    ENRICH["FUNCTIONAL_ENRICHMENT<br>(fgsea)"]
    CANDIDATES["CANDIDATE_GENE_PRIORITIZATION"]

    RNAPROCESSING -->  PCA
    RNAPROCESSING --> DETEMP
    RNAPROCESSING --> DEIMM
    DETEMP --> ENRICH
    DEIMM --> ENRICH
    funcdb --> ENRICH
    DETEMP --> CANDIDATES
    DEIMM --> CANDIDATES
    ENRICH --> CANDIDATES
```
