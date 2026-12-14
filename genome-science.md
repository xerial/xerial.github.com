---
layout: page
title: Genome Sciences
---

These projects were developed at the Morishita Laboratory, University of Tokyo, from 2004 to 2014. The web services listed below are no longer online; see the papers on the [Publications]({{BASE_PATH}}/publication) page for details.

### Personal Genome Analysis

 * [Silk](http://xerial.org/silk): Cluster computing platform for genome sciences

Personal genome analysis involves massive amounts of data analysis: genome sequence alignment, SNP calls, finding disease-related mutations, etc. These analyses involve a lot of data management (e.g., compression, file I/O, table joins, filtering). Silk supports running these complex data analysis pipelines on a cluster.

### Genome Browser
 * [**UTGB Toolkit**](https://github.com/xerial/utgb) ([paper](https://doi.org/10.1093/bioinformatics/btp350))

UTGB Toolkit is a bundle of Java libraries for developing web-based genome browsers. It includes a portable Tomcat server, the SQLite database engine (or connections to other DBMSs through JDBC), and an AJAX-style graphical user interface for data browsing, implemented with Google Web Toolkit (GWT).

#### Genome browsers developed with UTGB
- UTGB Medaka ([paper](https://doi.org/10.1093/nar/gkm765))
- MachiBase ([paper](https://doi.org/10.1093/nar/gkn694))
- WormTSS ([paper](https://doi.org/10.1101/gr.151571.112))

### Genome Sequence Alignment
  - [Genome Weaver](https://github.com/xerial/genome-weaver-align)

### The Primary Transcriptome of *C. elegans*

- WormTSS ([paper](https://doi.org/10.1101/gr.151571.112))

Despite the fundamental importance of transcription start sites (TSSs), little is known about TSSs in *C. elegans*. This is due to the high frequency of trans-splicing of *C. elegans* mRNAs, a process which post-transcriptionally removes RNA segments of variable length from the 5' end of mature mRNAs. WormTSS is a comprehensive collection of TSSs for trans-spliced genes generated from the sequencing of Illumina reads from pre-trans-splicing 5'-ends that were captured using a modified 5'-SAGE procedure. Our data provides an enabling resource for both experimental and theoretical analysis of gene structure and function in *C. elegans*.

### The *Saccharomyces Cerevisiae* Morphological Database (SCMD)

- SCMD ([paper](https://doi.org/10.1093/nar/gkh113))

The *Saccharomyces Cerevisiae* Morphological Database (SCMD) is a collection of micrographs of budding yeast mutants. Micrographs of mutants with altered cell morphology were taken at the Ohya Group, University of Tokyo, from a set of the haploid MATa deleted strains obtained from EUROSCARF. From the micrographs, disruptant cells are automatically extracted by our novel cell-image processing software developed at the Morishita Group, University of Tokyo.
