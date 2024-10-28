RNASeq YAML Configuration File Documentation
============================================

This document provides a detailed explanation of the YAML configuration file used for RNA sequencing (RNASeq) data analysis. The configuration file specifies settings for the STAR aligner, data directories, regions of interest, and sample information.

* * *

Table of Contents
-----------------

*   [Configuration](#configuration)
    *   [STAR Aligner Settings](#star-aligner-settings)
        *   [Alignment Parameters](#alignment-parameters)
        *   [Genomes](#genomes)
*   [Data Directories](#data-directories)
*   [Regions of Interest](#regions-of-interest)
*   [Samples](#samples)
    *   [SAMPLE1](#sample1)
    *   [SAMPLE2](#sample2)
*   [Notes](#notes)
*   [Example Usage](#example-usage)
*   [Conclusion](#conclusion)

* * *

Configuration
-------------

The `config` section contains settings related to the STAR aligner and genome references.

### STAR Aligner Settings

The `star` subsection includes parameters for configuring the STAR aligner.

#### Alignment Parameters

Under `alignment`, the `default` key lists the standard parameters passed to the STAR aligner for RNASeq data processing.

```yaml
"config":
  "star":
    "alignment":
      "default":
        - "--outSAMtype BAM Unsorted"
        - "--outSAMattributes NH HI AS NM MD"
        - "--outFilterMultimapNmax 20"
        - "--alignSJoverhangMin 6"
        - "--alignSJDBoverhangMin 6"
        - "--outFilterMismatchNmax 10"      
        - "--outFilterMismatchNoverLmax 0.3"
        - "--alignIntronMin 21"
        - "--alignIntronMax 1000000"
        - "--alignMatesGapMax 0"
        - "--outFilterType BySJout"
        - "--outFilterScoreMinOverLread 0.66"
        - "--outFilterMatchNminOverLread 0.66"
        - "--outSAMstrandField intronMotif"
        - "--outFilterIntronMotifs None"
        - "--alignSoftClipAtReferenceEnds Yes"
        - "--quantMode GeneCounts"
        - "--outSAMunmapped Within"
        - "--chimSegmentMin 12"
        - "--chimJunctionOverhangMin 12"
        - "--chimOutType WithinBAM"
        - "--chimMainSegmentMultNmax 10"
        - "--outSJfilterCountUniqueMin 3 1 1 1"
```

**Explanation of Parameters:**

*   `--outSAMtype BAM Unsorted`: Outputs alignments in BAM format without sorting.
*   `--outSAMattributes NH HI AS NM MD`: Includes specific attributes in the output:
    *   `NH`: Number of reported alignments for the read.
    *   `HI`: Alignment record number for reads with multiple alignments.
    *   `AS`: Alignment score.
    *   `NM`: Edit distance to the reference.
    *   `MD`: String encoding mismatched positions.
*   `--outFilterMultimapNmax 20`: Allows up to 20 multiple alignments per read.
*   `--alignSJoverhangMin 6`: Minimum overhang for spliced alignments.
*   `--alignSJDBoverhangMin 6`: Minimum overhang for annotated splice junctions.
*   `--outFilterMismatchNmax 10`: Maximum number of mismatches per read.
*   `--outFilterMismatchNoverLmax 0.3`: Maximum mismatch rate relative to read length.
*   `--alignIntronMin 21`: Minimum intron length.
*   `--alignIntronMax 1000000`: Maximum intron length.
*   `--alignMatesGapMax 0`: Maximum gap between paired reads (set to 0 to disable).
*   `--outFilterType BySJout`: Filters alignments using splice junctions.
*   `--outFilterScoreMinOverLread 0.66`: Minimum score over read length threshold.
*   `--outFilterMatchNminOverLread 0.66`: Minimum number of matched bases over read length threshold.
*   `--outSAMstrandField intronMotif`: Adds strand information compatible with Cufflinks.
*   `--outFilterIntronMotifs None`: No filtering based on intron motifs.
*   `--alignSoftClipAtReferenceEnds Yes`: Enables soft clipping at reference ends.
*   `--quantMode GeneCounts`: Counts reads per gene.
*   `--outSAMunmapped Within`: Includes unmapped reads in the BAM output.
*   `--chimSegmentMin 12`: Minimum length for chimeric segments.
*   `--chimJunctionOverhangMin 12`: Minimum overhang for chimeric junctions.
*   `--chimOutType WithinBAM`: Outputs chimeric alignments within the main BAM file.
*   `--chimMainSegmentMultNmax 10`: Maximum multiplicity for chimeric segments.
*   `--outSJfilterCountUniqueMin 3 1 1 1`: Filters splice junctions based on unique read counts.

#### Genomes

The `genomes` subsection specifies the reference genomes used.

```yaml
"genomes":
  "hg38_ref":
    "data": "/fasta_folder"
    "fasta": "Homo_sapiens_assembly38.fasta"
    "gtf": "gencode.v38.annotation.gtf"
    "sjdbOverhang": "150"
```

*   **`hg38_ref`**: Human genome reference (hg38).
    *   `data`: Directory path to genome data.
    *   `fasta`: Genome FASTA file name.
    *   `gtf`: Gene annotation GTF file name.
    *   `sjdbOverhang`: Length parameter for splice junction database (typically read length minus one).

* * *

Data Directories
----------------

The `data` section defines where raw and processed data files are located.

```yaml
"data":
  "fastq": "/fastq/raw"
  "trimmed": "/fastq/trimmed"
```

*   **`fastq`**: Directory containing raw FASTQ files.
*   **`trimmed`**: Directory for storing trimmed FASTQ files post-quality control.

* * *

Regions of Interest
-------------------

The `region_of_interest` section lists specific genomic regions for targeted analysis. This will create a BAM file that only contains the outlined regions of interest and can be useful to analyse a subset of the data (particularly if the CRAM files are very large)

```yaml
"region_of_interest":
  - "''chr1:151401724-151460494''"
  - "''chr1:173823653-173859808''"
```

*   Each item is a genomic coordinate in the format `chr:start-end`.
*   The double single quotes `''` ensure the string is correctly interpreted when parsed.

* * *

Samples
-------

The `samples` section contains detailed information about each sample to be processed. **Sample names like `SAMPLE1` and `SAMPLE2` are placeholders and should be replaced with your actual sample identifiers.**

### Sample Structure

Here's the general structure for defining samples:

```yaml
"samples":
  "<SAMPLE_NAME>":
    "genome": "<GENOME_REFERENCE>"
    "reads":
      "r1": "<FORWARD_READ_FILE>"
      "r2": "<REVERSE_READ_FILE>"
    "variations":
      "default":
      - "default"
```

*   **`<SAMPLE_NAME>`**: Replace with your sample's unique identifier.
*   **`<GENOME_REFERENCE>`**: Reference genome key defined under `genomes` (e.g., `hg38_ref`).
*   **`<FORWARD_READ_FILE>`**: Filename of the forward reads FASTQ file.
*   **`<REVERSE_READ_FILE>`**: Filename of the reverse reads FASTQ file.

### Configurable Sample Names

Replace the placeholders with your actual sample names and file paths. Here's an example:

```yaml
"samples":
  "Sample_A":
    "genome": "hg38_ref"
    "reads":
      "r1": "Sample_A_R1.fastq.gz"
      "r2": "Sample_A_R2.fastq.gz"
    "variations":
      "default":
      - "default"
  "Sample_B":
    "genome": "hg38_ref"
    "reads":
      "r1": "Sample_B_R1.fastq.gz"
      "r2": "Sample_B_R2.fastq.gz"
    "variations":
      "default":
      - "default"
```

**Explanation:**

*   **`Sample_A`** and **`Sample_B`** are your custom sample names.
*   Under each sample, specify:
    *   **`genome`**: The genome reference to use (must match a key under `genomes`).
    *   **`reads`**:
        *   `r1`: Forward read file for the sample.
        *   `r2`: Reverse read file for the sample.
    *   **`variations`**: Placeholder for variation analysis parameters (can be customized as needed).

**Original Sample Placeholders:**

```yaml
"samples":
  "SAMPLE1":  # Replace 'SAMPLE1' with your sample name
    "genome": "hg38_ref"
    "reads":
      "r1": "SAMPLE1_R1.fastq.gz"  # Replace with your forward read file
      "r2": "SAMPLE1_R2.fastq.gz"  # Replace with your reverse read file
    "variations":
      "default":
      - "default"
  "SAMPLE2":  # Replace 'SAMPLE2' with your sample name
    "genome": "hg38_ref"
    "reads":
      "r1": "SAMPLE2_R1.fastq.gz"  # Replace with your forward read file
      "r2": "SAMPLE2_R2.fastq.gz"  # Replace with your reverse read file
    "variations":
      "default":
      - "default"
```

* * *

Notes
-----

*   **Customizing Parameters**: Modify alignment parameters under `config -> star -> alignment -> default` as needed.
*   **Adding Samples**: To include more samples, replicate the sample structure under `samples` with your sample names.
*   **Genome References**: Additional genomes can be added under `config -> star -> genomes`.
*   **Regions of Interest**: Modify or add regions in `region_of_interest` to focus on different genomic areas. These regions will be extracted into a _subset_ BAM file.
*   **Sample Names**: Ensure that sample names are unique identifiers and do not contain spaces or special characters that might interfere with parsing.

* * *

Example Usage
-------------

1.  **Prepare Directories**: Ensure that the paths specified for data directories exist and are accessible.
2.  **Place FASTQ Files**: Place raw FASTQ files in the directory specified by `data -> fastq`.
3.  **Update Sample Names**: Replace placeholder sample names (`SAMPLE1`, `SAMPLE2`) with your actual sample identifiers in the configuration file.
4.  **Check Genome Data**: Verify that the genome FASTA and GTF files are correctly placed in the `data` directory specified under `genomes`.
5.  **Modify Parameters**: Adjust STAR aligner parameters if necessary for your analysis.
6.  **Run Pipeline**: Execute your RNASeq analysis pipeline, which will utilise this configuration file.

* * *

Conclusion
----------

This configuration file serves as a comprehensive template for setting up RNASeq data analysis using the STAR aligner. By adjusting the parameters and sample information—including replacing placeholder sample names with your actual sample identifiers—you can tailor the analysis to fit specific datasets and research objectives.

* * *

YAML Configuration File Example
===============================

Below is an example of a complete YAML configuration file with customizable sample names:

```yaml
"config":
  "star":
    "alignment":
      "default":
        - "--outSAMtype BAM Unsorted"
        - "--outSAMattributes NH HI AS NM MD"
        - "--outFilterMultimapNmax 20"
        - "--alignSJoverhangMin 6"
        - "--alignSJDBoverhangMin 6"
        - "--outFilterMismatchNmax 10"      
        - "--outFilterMismatchNoverLmax 0.3"
        - "--alignIntronMin 21"
        - "--alignIntronMax 1000000"
        - "--alignMatesGapMax 0"
        - "--outFilterType BySJout"
        - "--outFilterScoreMinOverLread 0.66"
        - "--outFilterMatchNminOverLread 0.66"
        - "--outSAMstrandField intronMotif"
        - "--outFilterIntronMotifs None"
        - "--alignSoftClipAtReferenceEnds Yes"
        - "--quantMode GeneCounts"
        - "--outSAMunmapped Within"
        - "--chimSegmentMin 12"
        - "--chimJunctionOverhangMin 12"
        - "--chimOutType WithinBAM"
        - "--chimMainSegmentMultNmax 10"
        - "--outSJfilterCountUniqueMin 3 1 1 1"
  "genomes":
    "hg38_ref":
      "data": "/project/RDS-SMS-GDT-RW/data/hg38_ref"
      "fasta": "Homo_sapiens_assembly38.fasta"
      "gtf": "gencode.v38.annotation.gtf"
      "sjdbOverhang": "150"

"data":
  "fastq": "/fastq/raw"
  "trimmed": "/fastq/trimmed"

"region_of_interest":
  - "''chr1:151401724-151460494''"
  - "''chr1:173823653-173859808''"

"samples":
  "YourSampleName1":  # Replace with your sample name
    "genome": "hg38_ref"
    "reads":
      "r1": "YourSampleName1_R1.fastq.gz"  # Replace with your forward read file
      "r2": "YourSampleName1_R2.fastq.gz"  # Replace with your reverse read file
    "variations":
      "default":
      - "default"
  "YourSampleName2":  # Replace with your sample name
    "genome": "hg38_ref"
    "reads":
      "r1": "YourSampleName2_R1.fastq.gz"  # Replace with your forward read file
      "r2": "YourSampleName2_R2.fastq.gz"  # Replace with your reverse read file
    "variations":
      "default":
      - "default"
```

* * *

By following this documentation and replacing placeholders with your specific information, you can effectively configure your RNASeq analysis pipeline.