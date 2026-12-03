# Aedes aegypti Transcriptomics Workflow

```mermaid
---
config:
    layout: elk
    elk:
        mergeEdges: true
        nodePlacementStrategy: BRANDES_KOEPF
    flowchart:
        nodeSpacing: 20
        rankSpacing: 30
        padding: 5
---
flowchart TD
    %% samples[/"samplesheet.csv<br>temperature, infection status,<br>life stage, replicate"/]
    genome[/"Ae. aegypti reference genome FASTA"/]
    gtf[/"Gene annotation GTF"/]
    immunelist[/"Curated immune gene list"/]
    funcdb[/"Functional annotation DB<br>GO / KEGG"/]

    REAR["REAR_AND_TREAT<br>Rear mosquitoes under different temperature conditions"]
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
    PCA["PCA_AND_SAMPLE_CLUSTERING"]
    DEIMM["DE_IMMUNE_INFECTION_x_TEMP"]
    DETEMP["DE_TEMPERATURE"]
    DESTAGE["DE_LIFE_STAGE"]
    %% adding in
    subgraph RNAPROCESSING["RNA_PROCESS"]
        direction LR
        COLLECT["COLLECT_SAMPLES"]
        SEQ["EXTRACT_AND_SEQUENCE"]
        TRIM["READ_TRIMMING"]
        READQC["READ_QC"]
        INDEX["INDEX_GENOME"]
        ALIGN["ALIGN_TO_INDEX"]
        COUNT["GENE_COUNTS"]
        COLLECT --> SEQ --> TRIM --> READQC --> INDEX --> ALIGN --> COUNT 
    end

    ENRICH["FUNCTIONAL_ENRICHMENT"]
    ANNOTATE["ANNOTATE_DE_GENES"]
    CANDIDATES["CANDIDATE_GENE_PRIORITIZATION"]

    REAR --> RNAPROCESSING
    RNAPROCESSING -->  PCA
    RNAPROCESSING --> DETEMP
    RNAPROCESSING --> DESTAGE
    RNAPROCESSING --> DEIMM
    immunelist --> DEIMM
    DETEMP -- DE gene lists --> ENRICH
    DESTAGE -- DE gene lists --> ENRICH
    DEIMM -- DE gene lists --> ENRICH
    funcdb --> ENRICH
    ENRICH --> ANNOTATE
    gtf --> ANNOTATE
    genome --> ANNOTATE
    ENRICH --> CANDIDATES
    immunelist --> CANDIDATES
```