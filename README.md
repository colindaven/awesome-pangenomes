[![DOI](https://zenodo.org/badge/608649460.svg)](https://doi.org/10.5281/zenodo.18208384)

# awesome-pangenomes
## A list of software capable of analyzing mainly **eukaryotic** genomes for pangenomics. 

A new section for microbial genomes has also been added, these tools may not scale to large genomes. 

:rocket: indicates a popular repository

## Contents
- [Important blog posts](#important-blog-posts)
- [Pangenome construction](#pangenome-construction)
- [Pangenome construction with De Bruijn graphs](#pangenome-construction-with-de-bruijn-graphs)
- [Pangenome pipelines](#pangenome-pipelines)
- [Annotating pangenomes](#annotating-pangenomes)
- [Short read alignment to a pangenome graph](#short-read-alignment-to-a-pangenome-graph)
- [Long read alignment to a pangenome graph](#long-read-alignment-to-a-pangenome-graph)
- [SNP and Structural Variant callers and genotypers](#snp-and-structural-variant-callers-and-genotypers)
- [Transcriptome analysis](#transcriptome-analysis)
- [Methylation analysis](#methylation-analysis)
- [Pangenome viewers - interactive](#pangenome-viewers---interactive)
- [Pangenome viewers - static](#pangenome-viewers---static)
- [Graph analysis and quality assessment](#graph-analysis-and-quality-assessment)
- [Graph validation tools](#graph-validation-tools)
- [Pangenome comparison](#pangenome-comparison)
- [Pangenome tools for microbes](#pangenome-tools-for-microbes)
- [File formats](#file-formats)
- [Miscellaneous tools](#miscellaneous-tools)
- [Libraries to explore pangenomes](#libraries-to-explore-pangenomes)
- [Tutorials_and_reviews](#tutorials-and-reviews)
- [Other lists of pangenome tools](#other-lists-of-pangenome-tools) 

# Important blog posts

* (2014-2019) **Heng Li's Blog: The Birth of GFA and Pangenome Models** 
  This series of posts serves as a modern history of the core problems and solutions in pangenomics. 
  * [A proposal of the Graphical Fragment Assembly format](https://lh3.github.io/2014/07/19/a-proposal-of-the-grapical-fragment-assembly-format)
  * [First update on GFA](https://lh3.github.io/2014/07/23/first-update-on-gfa)
  * [On the graphical representation of sequences](https://lh3.github.io/2014/07/25/on-the-graphical-representation-of-sequences)
  * [On a reference pan-genome model (Part I)](https://lh3.github.io/2019/07/08/on-a-reference-pan-genome-model)
  * [On a reference pan-genome model (Part II)](https://lh3.github.io/2019/07/12/on-a-reference-pan-genome-model-part-ii)

* (2019) [Untangling-graphical-pangenomics](https://ekg.github.io/2019/07/09/Untangling-graphical-pangenomics) Excellent blog by Erik Garrison explaining the differences between rGFA and GFA formats, and why reference bias is a problem.

* (2024) [On the definition of pangenome](https://lh3.github.io/2024/03/29/what-is-a-pangenome) In this post, Heng Li traces the definition of "pangenome" from its 2005 bacterial origins on.

# Toolkits

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [odgi](https://github.com/pangenome/odgi) | [GitHub](https://github.com/pangenome/odgi) | Fast toolkit based on odgi format | :rocket: |
| [vg](https://github.com/vgteam/vg) | [GitHub](https://github.com/vgteam/vg) | Full featured construction, mapping and SNP calling toolkit based on multiple formats. | :rocket: |
| [gaftools](https://github.com/marschall-lab/gaftools) | [GitHub](https://github.com/marschall-lab/gaftools) | Toolkit for GAF (Graph Alignment Format) sorting and manipulation. | |
| [gfakluge](https://github.com/edawson/gfakluge) | [GitHub](https://github.com/edawson/gfakluge) | Toolkit and c++ API for GFA manipulation | |
| [gfatools](https://github.com/lh3/gfatools) | [GitHub](https://github.com/lh3/gfatools) | Toolkit for GFA parsing and conversion | |
| [gretl](https://github.com/MoinSebi/gretl) | [GitHub](https://github.com/MoinSebi/gretl) ([paper](https://github.com/MoinSebi/gretl)) | Statistics and analysis for GFA files, written in Rust | |
| [pgr-tk](https://github.com/GeneDx/pgr-tk) | [GitHub](https://github.com/GeneDx/pgr-tk) | A PanGenomic Research Toolkit, output of this process is not a GFA file. | |
| [GraSuite](https://forge.ird.fr/diade/GraSuite) | [Forge](https://forge.ird.fr/diade/GraSuite) | A suite of tools for GFA pangenomes and graph manipulation and pangenome. | |
| [gratools](https://forge.ird.fr/diade/gratools) | [Forge](https://forge.ird.fr/diade/gratools) ([preprint](https://www.biorxiv.org/content/10.64898/2025.12.01.691558v1.abstract?%3Fcollection=)) | Handle GFA genomes quickly, calculate node depth and other operations | |

# Pangenome construction

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [Minigraph](https://github.com/lh3/minigraph) | [GitHub](https://github.com/lh3/minigraph) ([paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-020-02168-z)) | Fast method by Heng Li, produces referenceGFA (rGFA) format | |
| [minigraph_cactus](https://github.com/ComparativeGenomicsToolkit/cactus) | [GitHub](https://github.com/ComparativeGenomicsToolkit/cactus) and [docs](https://github.com/ComparativeGenomicsToolkit/cactus/blob/master/doc/pangenome.md) ([paper](https://www.nature.com/articles/s41592-023-01896-0)) | Cactus-based pangenome construction | :rocket: |
| [PGGB](https://github.com/pangenome/pggb) | [GitHub](https://github.com/pangenome/pggb) ([paper](https://www.nature.com/articles/s41592-024-02430-3)) | Pangenome Graph Builder, calculates SNPs as part of the pipeline. Produces GFA and odgi. | :rocket: |
| [pangene](https://github.com/lh3/pangene) | [GitHub](https://github.com/lh3/pangene) ([paper](https://academic.oup.com/bioinformatics/article/40/7/btae456/7718494?login=true)) | Pangene constructs a pangenome gene graph from one protein sequence | |
| [Pantools v3+](https://git.wur.nl/bioinformatics/pantools) | [Git](https://git.wur.nl/bioinformatics/pantools) ([paper](https://academic.oup.com/bioinformatics/article-abstract/38/18/4403/6647839)) | Fully featured construction of pangenome graphs | |
| [PSVCP](https://github.com/wjian8/psvcp_v1.01) | [GitHub](https://github.com/wjian8/psvcp_v1.01) ([paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-023-02861-9)) | Add PAV to the linear genome to construct a pangenome. | |
| [PHG Practical Haplotype Graph](https://bitbucket.org/bucklerlab/practicalhaplotypegraph/wiki/Home) | [Bitbucket](https://bitbucket.org/bucklerlab/practicalhaplotypegraph/wiki/Home) ([paper](https://acsess.onlinelibrary.wiley.com/doi/10.1002/tpg2.20009)) | Practical Haplotype Graph | |
| [PATO](https://github.com/irycisBioinfo/PATO) | [GitHub](https://github.com/irycisBioinfo/PATO) ([paper](https://academic.oup.com/bioinformatics/article/37/23/4564/6384566)) | R package for pangenome construction | |
| [Chrom_mini_graph](https://github.com/gaojunxuan/chrom_mini_graph) | [GitHub](https://github.com/gaojunxuan/chrom_mini_graph) ([poster](https://www.cs.toronto.edu/~kgao/assets/pdf/CMG-Poster.pdf)) | Generate and map reads onto a coloured minimizer pangenome graph | |
| [GET_PANGENES](https://github.com/Ensembl/plant-scripts/tree/master/pangenes) | [GitHub](https://github.com/Ensembl/plant-scripts/tree/master/pangenes) ([paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-023-03071-z)) | Perl scripts used by the Ensembl pangenome project | |
| [impg](https://github.com/ekg/impg) | [GitHub](https://github.com/ekg/impg) | Create an implicit pangenome graph for a homologous target region, then use output bed files to extract sequences for PGGB etc. | |
| [MGRgraph](https://github.com/LeilyR/Multi-genome-Reference) | [GitHub](https://github.com/LeilyR/Multi-genome-Reference) ([preprint](https://www.biorxiv.org/content/10.1101/2020.04.11.036871)) | An algorithm to Build a Multi-genome Reference (warning - limited scalability) | |
| [MEMO](https://github.com/StephenHwang/MEMO) | [GitHub](https://github.com/StephenHwang/MEMO) ([preprint](https://www.biorxiv.org/content/10.1101/2024.05.20.595044)) | MEMO constructs a pangenome and index and allows kmer based conservation analysis | |
| [poasta](https://github.com/broadinstitute/poasta) | [GitHub](https://github.com/broadinstitute/poasta) | Fast, gap-affine sequence-to-graph and partial order aligner and MSA construction | |
| [SEQWISH](https://github.com/ekg/seqwish) | [GitHub](https://github.com/ekg/seqwish) ([paper](https://academic.oup.com/bioinformatics/article/39/1/btac743/6854971)) | Unbiased pangenome graphs | |
| [seqrush](https://github.com/pangenome/seqrush) | [GitHub](https://github.com/pangenome/seqrush) | Parallel pangenome construction using a simplified seqwish like algorithm. | |
| [pannagram](https://github.com/iganna/pannagram) | [GitHub](https://github.com/iganna/pannagram) ([preprint](https://www.biorxiv.org/content/10.1101/2025.02.07.637071)) | Construct pangenomes and find SVs using blast, mafft and R tools (do not confuse with panagram) | |
| [pandagma](https://github.com/legumeinfo/pandagma) | [GitHub](https://github.com/legumeinfo/pandagma) | Calculate pan-gene sets from a collection of genome assemblies and their annotations | |
| [Panscan](https://github.com/CATG-Github/panscan) | [GitHub](https://github.com/CATG-Github/panscan) | Construct a matrix and identify novel sequences, SVs, and repetitive regions. Requires Gencode GFF3s. Human orientated. | |
| [CoreDetector](https://github.com/mfruzan/CoreDetector) | [GitHub](https://github.com/mfruzan/CoreDetector) ([paper](https://academic.oup.com/bioinformatics/article/39/11/btad628/7329718)) | CoreDetector: a flexible and efficient program for core-genome identification | |
| [PanKmer](https://gitlab.com/salk-tm/pankmer) | [GitLab](https://gitlab.com/salk-tm/pankmer) ([paper](https://academic.oup.com/bioinformatics/article/39/10/btad621/7319363)) | PanKmer: k-mer-based and reference-free pangenome analysis | |
| [Panaln](https://github.com/Lilu-guo/Panaln) | [GitHub](https://github.com/Lilu-guo/Panaln) | Pangenome construction and read alignment | |
| [AlfaPang](https://github.com/AdamCicherski/AlfaPang) | [GitHub](https://github.com/AdamCicherski/AlfaPang) ([paper](https://almob.biomedcentral.com/articles/10.1186/s13015-025-00277-7)) | alignment free algorithm for pangenome graph construction | |

# Pangenome construction with De Bruijn graphs

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [Bifrost](https://github.com/pmelsted/bifrost) | [GitHub](https://github.com/pmelsted/bifrost) ([paper](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-020-02135-8)) | Bifrost: highly parallel construction and indexing of colored de Bruijn graphs | |
| [TwoPaCo](https://github.com/medvedevgroup/TwoPaCo) | [GitHub](https://github.com/medvedevgroup/TwoPaCo) ([paper](https://academic.oup.com/bioinformatics/article/33/24/4024/2725383)) | TwoPaCo: an efficient algorithm to build the compacted de Bruijn graph | |
| [Nexus](https://github.com/biointec/nexus) | [GitHub](https://github.com/biointec/nexus) ([paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-023-05531-6)) | Pangenome de Bruijn graph construction using the bidirectional algorithm | |
| [Graphite](https://github.com/MGXlab/Graphite) | [GitHub](https://github.com/MGXlab/Graphite) ([paper](https://academic.oup.com/nargab/article/6/4/lqae142/7832412)) | Graphite: painting genomes using a colored de Bruijn graph | |
| [BCALM 2](https://github.com/GATB/bcalm) | [GitHub](https://github.com/GATB/bcalm) ([paper](https://pubmed.ncbi.nlm.nih.gov/27307618/)) | State-of-the-art ultra-low memory and fast de Bruijn graph construction from sequencing data, convertible to GFA | |

# Pangenome pipelines

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [nf-core pangenome](https://github.com/nf-core/pangenome) | [GitHub](https://github.com/nf-core/pangenome) ([paper](https://doi.org/10.1093/bioinformatics/btae609)) | A scalable Nextflow approach to building pangenomes with PGGB with visualization | |

# Annotating pangenomes

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [GrAnnoT](https://forge.ird.fr/diade/dynadiv/grannot) | [Forge](https://forge.ird.fr/diade/dynadiv/grannot) ([preprint](https://www.biorxiv.org/content/10.1101/2025.02.26.640337v1)) | Transfer linear genomic annotations through a pangenome GFA graph | |
| [Annotation_scripts](https://github.com/jmonlong/manu-vggafannot/tree/main/analysis) | [GitHub](https://github.com/jmonlong/manu-vggafannot/tree/main/analysis) ([preprint](https://www.biorxiv.org/content/10.1101/2024.10.12.618009v1)) | Annotate a minigraph-cactus pangenome | |

# Short read alignment to a pangenome graph

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [vg giraffe](https://github.com/vgteam/vg) | [GitHub](https://github.com/vgteam/vg) | Faster and more modern alternative to vg map | :rocket: |
| [vg map](https://github.com/vgteam/vg) | [GitHub](https://github.com/vgteam/vg) | Original but obsolete vg mapper (superseded by vg giraffe) | |
| [Hisat2](https://github.com/DaehwanKimLab/hisat2) | [GitHub](https://github.com/DaehwanKimLab/hisat2) | Alignment to pangenome graphs | |
| [Minigraph](https://github.com/lh3/minigraph) | [GitHub](https://github.com/lh3/minigraph) | Construct graphs or align short or long reads to graphs | |
| [Chrom_mini_graph](https://github.com/gaojunxuan/chrom_mini_graph) | [GitHub](https://github.com/gaojunxuan/chrom_mini_graph) | Generate and map reads onto a coloured minimizer pangenome graph | |
| [Panaln](https://github.com/Lilu-guo/Panaln) | [GitHub](https://github.com/Lilu-guo/Panaln) | Pangenome construction and read alignment | |
| [theseus](https://github.com/albertjimenezbl/theseus-lib) | [GitHub](https://github.com/albertjimenezbl/theseus-lib) ([preprint](https://www.biorxiv.org/content/10.64898/2026.02.12.705572v1)) | A fast and optimal sequence to graph alignment library and non-greedy implementation | |

# Long read alignment to a pangenome graph

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [GraphAligner](https://github.com/maickrau/GraphAligner) | [GitHub](https://github.com/maickrau/GraphAligner) | Fast long read graph aligner | :rocket: |
| [vg giraffe](https://github.com/vgteam/vg) | [GitHub](https://github.com/vgteam/vg) | Vg giraffe can now align long reads to graphs | :rocket: |
| [Minigraph](https://github.com/lh3/minigraph) | [GitHub](https://github.com/lh3/minigraph) | Construct graphs or align short or long reads to graphs | |
| [GraphChainer](https://github.com/algbio/GraphChainer) | [GitHub](https://github.com/algbio/GraphChainer) | Built on codebase of GraphAligner | |
| [Spades Pathracer](https://github.com/eodus/pathracer#sec4.3) | [GitHub](https://github.com/eodus/pathracer#sec4.3) | Align long reads to genomic graphs | |
| [Minichain](https://github.com/at-cg/minichain) | [GitHub](https://github.com/at-cg/minichain) | Align long reads to pangenomes in GFA or rGFA format | |
| [PanAligner](https://github.com/at-cg/PanAligner) | [GitHub](https://github.com/at-cg/PanAligner) | Align long reads to pangenomes | |
| [poasta](https://github.com/broadinstitute/poasta) | [GitHub](https://github.com/broadinstitute/poasta) | Fast, gap-affine sequence-to-graph and partial order aligner and MSA construction | |
| [PALSS](https://github.com/ldenti/palss) | [GitHub](https://github.com/ldenti/palss) ([paper](https://doi.org/10.1101/gr.280567.125)) | Pangenome Graph Augmentation from Long-reads Specific Strings | |
| [TagAlign](https://github.com/asulovar/tagalign) | [GitHub](https://github.com/asulovar/tagalign) ([paper]( x )) | Align long reads to a pangenomic graph but keep GRCh38 coordinates | |


# SNP and Structural Variant callers and genotypers

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [vg call](https://github.com/vgteam/vg) | [GitHub](https://github.com/vgteam/vg) | Variant caller for pangenomes, with gam or GAF output | :rocket: |
| [vg surject](https://github.com/vgteam/vg) | [GitHub](https://github.com/vgteam/vg) | surject to linear reference, then use linear SNP caller like Freebayes, Deepvariant etc | :rocket: |
| [Paragraph](https://github.com/Illumina/paragraph) | [GitHub](https://github.com/Illumina/paragraph) | A suite of graph-based genotyping tools for short read data | |
| [Pangenie](https://github.com/eblerjana/pangenie) | [GitHub](https://github.com/eblerjana/pangenie) | kmer-based SV genotyping using short reads. Chiefly intended for diploids | |
| [Deepvariant](https://github.com/google/deepvariant/blob/r1.6/docs/deepvariant-vg-case-study.md) | [GitHub](https://github.com/google/deepvariant/blob/r1.6/docs/deepvariant-vg-case-study.md) | Case study of deep variant SNP calling on vg giraffe aligned bam files | |
| [Varigraph](https://github.com/JiaoLab2021/varigraph) | [GitHub](https://github.com/JiaoLab2021/varigraph) ([preprint](https://www.biorxiv.org/content/10.1101/2025.02.17.638628v1)) | A pangenome graph based genotyper for diploid and polyploid genomes | |
| [GraphTyper](https://github.com/DecodeGenetics/graphtyper) | [GitHub](https://github.com/DecodeGenetics/graphtyper) | A graph SV genotyper (does not call SVs) | |
| [SVarp](https://github.com/asylvz/SVarp) | [GitHub](https://github.com/asylvz/SVarp) | Use long reads to detect structural variants in a GFA format pangenome. | |
| [bubblegun](https://github.com/fawaz-dabbaghieh/bubble_gun) | [GitHub](https://github.com/fawaz-dabbaghieh/bubble_gun) | A tool for detecting Bubbles and Superbubbles | |
| [PHI Pangenome-based Haplotype Inference](https://github.com/at-cg/PHI) | [GitHub](https://github.com/at-cg/PHI) ([preprint](https://www.biorxiv.org/content/10.1101/2024.10.27.620212v1)) | A genotyper using low coverage short or long reads | |
| [Ctyper](https://github.com/ChaissonLab/Ctyper) | [GitHub](https://github.com/ChaissonLab/Ctyper) | Allele-specific and copy number specific genotyping using pangenomes | |
| [rs-gfa-utils](https://github.com/chfi/rs-gfa-utils) | [GitHub](https://github.com/chfi/rs-gfa-utils) | Rust utils for GFA format operations including ultrabubble (SV) to VCF, GAF to PAF, subgraphs etc | |
| [BayesTyper](https://github.com/bioinformatics-centre/BayesTyper) | [GitHub](https://github.com/bioinformatics-centre/BayesTyper) ([paper](https://pubmed.ncbi.nlm.nih.gov/29915429/)) | Accurate genotyping across variant classes and lengths using variant graphs | |
| [Swave](https://github.com/songbowang125/Swave) | [GitHub](https://github.com/songbowang125/Swave) ([preprint](https://www.biorxiv.org/content/10.1101/2025.07.06.663386v1.abstract)) | Detect SVs from a (minigraph) pangenome graph (free for non-commercial use) | |
| [APAV](https://github.com/SJTU-CGM/APAV) | [GitHub](https://github.com/SJTU-CGM/APAV) ([paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1013288)) | A pangenome PAV detection and visualization toolkit in Perl and Python | |
| [PangenomeX](https://github.com/Nevermore233/PangenomeX) | [GitHub](https://github.com/Nevermore233/PangenomeX) ([paper](https://academic.oup.com/bib/article/26/5/bbaf550/8293245?login=true)) | Pangenome shallow CNV caller in python. Requires building indices | |
| [SVPG](https://github.com/coopsor/SVPG) | [GitHub](https://github.com/coopsor/SVPG) ([paper](https://doi.org/10.1038/s41592-026-03219-2)) | Structural Variant detection and rapid augmentation of Pangenome Graphs using long-read data | |
| [Floco](https://github.com/hugocarmaga/floco) | [GitHub](https://github.com/hugocarmaga/floco) ([preprint](https://www.biorxiv.org/content/10.1101/2025.11.21.689771v1.abstract?%3Fcollection=)) | Call individual node copy number on pangenome graphs | |
| [DipGenie](https://github.com/gsc74/DipGenie) | [GitHub](https://github.com/gsc74/DipGenie) ([Preprint](https://doi.org/10.1101/2025.11.26.690754)) | Pangenome graph-based phased diploid genome inference. Like Pangenie, works on GFA input but optimized for phased diploids | |
| [Cosigt](https://github.com/davidebolo1993/cosigt) | [GitHub](https://github.com/davidebolo1993/cosigt) ([paper, see Figure 4 and Methods](https://www.nature.com/articles/s41586-024-07911-1#Sec5)) | Pangenome-based structural genotyping through haplotype inference | |
| [giggles](https://github.com/samarendra-pani/giggles) | [GitHub](https://github.com/samarendra-pani/giggles) | Genotype Inference using Genome Graphs and long reads | |
| [pantree](https://github.com/oclb/pantree)|[GitHub](https://github.com/oclb/pantree)| Pantree converts a pangenome graph .gfa file into a .vcf file containing variants identified in the graph | |

# Transcriptome analysis

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [pantas](https://github.com/AlgoLab/pantas) | [GitHub](https://github.com/AlgoLab/pantas) | Haplotype aware differential quantification of alternative splicing events on spliced pangenome graphs | |
| [rpvg](https://github.com/jonassibbesen/rpvg) | [GitHub](https://github.com/jonassibbesen/rpvg) | Infer the expression of haplotype-specific transcript paths using RNA-seq reads aligned to a spliced pangenome graph | |
| [PanGraphRNA](https://github.com/cma2015/PanGraphRNA) | [GitHub](https://github.com/cma2015/PanGraphRNA) ([paper](https://onlinelibrary.wiley.com/doi/full/10.1111/jipb.70231)) | A docker and galaxy based platform for graph pangenome-based RNA-seq analysis | |

# Methylation analysis

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [methylGrapher](https://github.com/twlab/methylGrapher?tab=readme-ov-file) | [GitHub](https://github.com/twlab/methylGrapher?tab=readme-ov-file) | Align bisulfite reads to a pangenome GFA graph and call methylation | |

# Repeat analysis

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [Pantera](https://github.com/piosierra/pantera) | [GitHub](https://github.com/piosierra/pantera) | Identification of transposon element families from a set of pangenomes | |
| [GraffeTE](https://github.com/cgroza/GraffiTE) | [GitHub](https://github.com/cgroza/GraffiTE) ([paper](https://www.nature.com/articles/s41467-024-53294-2)) | A unified framework to analyze transposable element insertion polymorphisms using graph-based methods | |

# Metagenome analysis

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [Pantax](https://github.com/LuoGroup2023/PanTax) | [GitHub](https://github.com/LuoGroup2023/PanTax) | Pantax attempts to provide strain level metagenomic attribution for short or long reads (but requires the licensed Gurobi optimizer) | |

# Pangenome viewers - interactive

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [JBrowse 2](https://jbrowse.org) | [GitHub](https://github.com/cmdcolin/jbrowse-components) / [Web](https://jbrowse.org) | Web based genome browser with synteny views and plugins for multiple-alignments and graph displays that can be extracted from minigraph-cactus HAL files. Great tutorials | :rocket: |
| [SloppyyGFA](https://mdondrup.github.io/SloppyyGFA/) | [GitHub](https://mdondrup.github.io/SloppyyGFA/) | A sloppy :-) vibe coded visualization of GFA files in just your browser | :rocket: |
| [BandageNG](https://github.com/asl/BandageNG) | [GitHub](https://github.com/asl/BandageNG) | Fork of Bandage that allows you to select and color paths and walks in the graph | :rocket: |
| [SeqTubemap](https://github.com/vgteam/sequenceTubeMap) | [GitHub](https://github.com/vgteam/sequenceTubeMap) | Elegant path visualization for smaller regions of a pangenome from the vg team | :rocket: |
| [MoMI-G](https://github.com/MoMI-G/MoMI-G/) | [GitHub](https://github.com/MoMI-G/MoMI-G/) | Genome graph browser for SVs visualization. User can filter and visualize annotations and inspect SVs with read alignments over the genome graph. | :rocket: |
| [pangene](https://github.com/lh3/pangene) | [GitHub](https://github.com/lh3/pangene) | Pangene can visualize one protein set mapped to x genomes to check synteny and presence/absence of genes. | :rocket: |
| [Panagram](https://github.com/kjenike/panagram) | [GitHub](https://github.com/kjenike/panagram) | Alignment-free pangenome browser and analysis toolkit, can analyze and plot k-mer conservation (do not confuse with pannagram above) | |
| [VAG](https://github.com/lipingfangs/VAG) | [GitHub](https://github.com/lipingfangs/VAG) | Visualization of short sequence alignments in a pangenome | |
| [Bandage](https://github.com/rrwick/Bandage) | [GitHub](https://github.com/rrwick/Bandage) | Visualize GFA files in an interactive standalone app. Not maintained, see BandageNG | :rocket: |
| [Panache](https://github.com/SouthGreenPlatform/panache) | [GitHub](https://github.com/SouthGreenPlatform/panache) | View linearized pangenomes | |
| [Waragraph](https://github.com/chfi/waragraph) | [GitHub](https://github.com/chfi/waragraph) | Pangenome graph visualization | |
| [PanGraphViewer](https://github.com/TF-Chan-Lab/panGraphViewer) | [GitHub](https://github.com/TF-Chan-Lab/panGraphViewer) | Desktop and web versions. Based on cytoscape.js. Can get to chromosome coordinates, allows VCF input. | |
| [Wally](https://github.com/tobiasrausch/wally#subcommand-gfa-visualization-of-pan-genome-graphs-work-in-progress) | [GitHub](https://github.com/tobiasrausch/wally#subcommand-gfa-visualization-of-pan-genome-graphs-work-in-progress) | View GFA (Work in progress 2023) | |
| [VRPG](https://github.com/codeatcg/VRPG) | [GitHub](https://github.com/codeatcg/VRPG) | View rGFA or GFA, written in python and html | |
| [Pantograph](https://help.pantograph.computomics.com/) | [Web](https://help.pantograph.computomics.com/) | is a commercial pangenome graph viewer option | |
| [PGV](https://github.com/w-gao/pgv) | [GitHub](https://github.com/w-gao/pgv) | A web based viewer similar to SeqTubeMap | |
| [Pancat](https://github.com/Tharos-ux/pancat) | [GitHub](https://github.com/Tharos-ux/pancat) | Scripts to filter and visualize GFA files | |
| [gfaestus](https://github.com/chfi/gfaestus) | [GitHub](https://github.com/chfi/gfaestus) | GFA visualizer, GPU-accelerated using Vulkan | |
| [gfaviz](https://github.com/ggonnella/gfaviz) | [GitHub](https://github.com/ggonnella/gfaviz) | Graphical interactive tool for the visualization of sequence graphs in GFA format | |
| [AGB](https://github.com/almiheenko/AGB) | [GitHub](https://github.com/almiheenko/AGB) | Interactive assembly graph browser | |
| [graphgenomeviewer](https://cmdcolin.github.io/graphgenomeviewer/) | [Web](https://cmdcolin.github.io/graphgenomeviewer/) | Web based viewer for small to medium GFA files | |
| [strangepg](https://github.com/qwx9/strangepg) | [GitHub](https://github.com/qwx9/strangepg) | A modern GFA viewer and alternative to the Bandage tool | |
| [savanache](https://forge.ird.fr/diade/savanache/savanache/) | [Forge](https://forge.ird.fr/diade/savanache/savanache/) ([preprint](https://www.biorxiv.org/content/10.64898/2026.05.05.722901v1)) | A browser based viewer appropriate for GFA files from minigraph-cactus | |

# Pangenome viewers - static

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [odgi](https://github.com/pangenome/odgi) | [GitHub](https://github.com/pangenome/odgi) | can generate genome wide static images from an odgi or gfa file | :rocket: |
| [plotsr](https://github.com/schneebergerlab/plotsr) | [GitHub](https://github.com/schneebergerlab/plotsr) | Plotsr generates high-quality visualisation of synteny and structural rearrangements between multiple linear genomes | |
| [vg viz](https://github.com/vgteam/vg) | [GitHub](https://github.com/vgteam/vg) | generates static images from a vg compatible file. Deprecated in 2026 | |
| [gfalook](https://github.com/pangenome/gfalook) | [GitHub](https://github.com/pangenome/gfalook) | A 2026 reimplementation of odgi viz in rust with more features. | |

# Graph analysis and quality assessment

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [PG-SCunK](https://github.com/cumtr/PG-SCUnK/) | [GitHub](https://github.com/cumtr/PG-SCUnK/) ([preprint](https://www.biorxiv.org/content/10.1101/2025.04.03.646777v1)) | assess graph representation quality using unique kmers from source genomes | |
| [Panacus](https://github.com/marschall-lab/panacus) | [GitHub](https://github.com/marschall-lab/panacus) ([paper](https://academic.oup.com/bioinformatics/article/40/12/btae720/7914008)) | Panacus: fast and exact pangenome growth and core size estimation | |
| [Pansel](https://github.com/mzytnicki/pansel) | [GitHub](https://github.com/mzytnicki/pansel) | Find overdiverse or underdiverse regions in a GFA pangenome. | |

# Graph validation tools

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [vg validate](https://github.com/vgteam/vg) | [GitHub](https://github.com/vgteam/vg) | Validate vg graphs | |
| [odgi validate](https://github.com/pangenome/odgi) | [GitHub](https://github.com/pangenome/odgi) | Validate odgi graphs | |

# Pangenome comparison

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [junctions](https://github.com/urbanslug/junctions) | [GitHub](https://github.com/urbanslug/junctions) | Pangenome comparison using elastic-degenerate strings. | |
| [rs-pancat-compare](https://github.com/dubssieg/rs-pancat-compare) | [GitHub](https://github.com/dubssieg/rs-pancat-compare) | Pairwise pangenome graph comparison by the computation of a segmentation edit distance. | |

# Pangenome tools for microbes

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [Panaroo](https://github.com/gtonkinhill/panaroo) | [Github](https://github.com/gtonkinhill/panaroo) ([paper](10.1186/s13059-020-02090-4)) | Popular prokaryotic analysis pipeline for up to 10k bacterial genomes  | :rocket: |
| [PPanGGOLiN](https://github.com/labgem/PPanGGOLiN) | [GitHub](https://github.com/labgem/PPanGGOLiN) ([paper](https://doi.org/10.1371/journal.pcbi.1007732)) | Partitioned pangenome graph, scale to >10k genomes - detection of regions of genomic plasticity - precomputed pangenomes available in [PanGBank](https://pangbank.genoscope.cns.fr/). | :rocket: |
| [Panalyze](https://github.com/downingtim/Panalyze) | [GitHub](https://github.com/downingtim/Panalyze) ([paper](https://doi.org/10.1093/bioadv/vbag071)) | Viral pangenome variation graphs - Construction, Refinement, Annotation, Visualisation, Manipulation | |
| [anvi'o](https://merenlab.org/2016/11/08/pangenomics-v2/) | [Web](https://merenlab.org/2016/11/08/pangenomics-v2/) ([paper](https://doi.org/10.1093/bioinformatics/btv421)) | Microbial pangenomics - Annotation, Construction, Visualization and Manipulation (can be used for eukaryotes too except for annotation) | :rocket: |
| [Roary](https://github.com/sanger-pathogens/Roary) | [GitHub](https://github.com/sanger-pathogens/Roary) ([paper](https://doi.org/10.7717/peerj.1319)) | A well-documented and feature-rich tool which works on Prokka gff files and has an entertaining FAQ. | |
| [pandora](https://github.com/iqbal-lab-org/pandora) | [GitHub](https://github.com/iqbal-lab-org/pandora) ([paper](https://link.springer.com/article/10.1186/s13059-021-02473-1)) | Pan-genome graph structure and algorithms for identifying variants across diverse samples | |

# File formats

| Format | Repository/Spec | Description | Status |
|--------|-----------------|-------------|--------|
| [GFA](http://gfa-spec.github.io/GFA-spec/GFA1.html) | [Spec](http://gfa-spec.github.io/GFA-spec/GFA1.html) | An assembly interchange format read by both vg and odgi | :rocket: |
| [odgi](https://github.com/pangenome/odgi) | [GitHub](https://github.com/pangenome/odgi) | Easy interconversion to main interchange format GFA. | :rocket: |
| [rGFA](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md) | [GitHub](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md) | An extended GFA format, rGFA contains extra tags and includes a reference sequence. See minigraph. | |
| [vg](https://github.com/vgteam/vg) | [GitHub](https://github.com/vgteam/vg) | Vg has its own mass of file formats: https://github.com/vgteam/vg/wiki/File-Formats#gam-graph-alignment--map-vgs-bam | |
| [PanSN-spec](https://github.com/pangenome/PanSN-spec) | [GitHub](https://github.com/pangenome/PanSN-spec) | A naming system for haplotypes in pangenomes. | :rocket: |
| [GAF - Graph Alignment Format](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md#the-graph-alignment-format-gaf) | [GitHub](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md#the-graph-alignment-format-gaf) | Created by minigraph, convertible by vg. Similar to PAF. | |
| [GAM - Graph Alignment/Map](https://github.com/vgteam/vg/wiki/File-Formats#gam-graph-alignment--map-vgs-bam) | [GitHub](https://github.com/vgteam/vg/wiki/File-Formats#gam-graph-alignment--map-vgs-bam) and [here](https://github.com/vgteam/libvgio/blob/master/deps/vg.proto#L38-L54) | Created by vg | |
| [pgbam](https://github.com/kokyriakidis/pgbam) | [GitHub](https://github.com/kokyriakidis/pgbam) | Bridging BAM alignments and pangenomic graph GAF alignments. | |
| [gbz-base](https://github.com/jltsiren/gbz-base) | [GitHub](https://github.com/jltsiren/gbz-base) | Pangenome file formats GBZ and GAF based on SQLite for interactive applications. | |

# Miscellaneous tools

| Tool | Repository | Description | Status |
|------|-----------|-------------|--------|
| [gfainject](https://github.com/chfi/gfainject) | [GitHub](https://github.com/chfi/gfainject) | Map short alignments in BAM format to a GFA (seems it is not a real aligner but a conversion tool). Output in GAF format. | |
| [GRAFIMO](https://github.com/pinellolab/GRAFIMO) | [GitHub](https://github.com/pinellolab/GRAFIMO) | GRAph-based Finding of Individual Motif Occurrences using vg. | |
| [rs-gfa](https://github.com/chfi/rs-gfa) | [GitHub](https://github.com/chfi/rs-gfa) | A GFA parser in Rust. | |
| [rs-gfa-utils](https://github.com/chfi/rs-gfa-utils) | [GitHub](https://github.com/chfi/rs-gfa-utils) | Rust utils for GFA format operations including ultrabubble (SV) to VCF, GAF to PAF, subgraphs etc | |
| [ropebwt3](https://github.com/lh3/ropebwt3) | [GitHub](https://github.com/lh3/ropebwt3) | Can construct and align sequences against huge TB scale references and retrieve haplotypes. | |
| [pollen](https://github.com/cucapra/pollen) | [GitHub](https://github.com/cucapra/pollen) | A nascent project to develop faster tools for pangenomics in python and Rust. Contains MyGFA, FlatGFA and slow_odgi. | |
| [mumemto](https://github.com/vikshiv/mumemto) | [GitHub](https://github.com/vikshiv/mumemto) | Use maximal unique matches to analyze and statically visualize a set of fasta sequences. | |
| [shredtools](https://github.com/vikshiv/shredtools) | [GitHub](https://github.com/vikshiv/shredtools) | Rapidly access gene level or syntenic MUMs in a Mumemto pangenome | |
| [gfa2bin](https://github.com/MoinSebi/gfa2bin) | [GitHub](https://github.com/MoinSebi/gfa2bin) | Convert various pangenome formats to Plink format for GWAS | |
| [vizitig](https://gitlab.inria.fr/vizisoft/vizitig) | [GitLab](https://gitlab.inria.fr/vizisoft/vizitig) ([preprint](https://www.biorxiv.org/content/10.1101/2025.04.19.649656v1)) | An all-in-one genomic and transcriptomic de Bruijn graph constructor | |
| [gafpack](https://github.com/pangenome/gafpack) | [GitHub](https://github.com/pangenome/gafpack) | Calculate node coverage from GAF alignments to GFA variation graphs. | |
| [TeraTools](https://github.com/ucfcbb/TeraTools) | [GitHub](https://github.com/ucfcbb/TeraTools) | Efficient terabase scale pangenome analysis tools for large datasets | |
| [Kente](https://github.com/treangenlab/Kente) | [GitHub](https://github.com/treangenlab/Kente) ([preprint](https://www.biorxiv.org/content/10.64898/2026.06.22.733643v1)) | A Graph-based Pangenomic Approach for Horizontal Gene Transfer Detection in Microbial Genomes | |
| [MSpangenome](https://github.com/inrae/MSpangepop) | [GitLab](https://forge.inrae.fr/pangepop/MSpangepop) ([preprint](https://doi.org/10.64898/2026.06.29.735168)) | Simulating population pangenomes under coalescent demographic models | |

# Libraries to explore pangenomes

| Library | Repository | Description | Status |
|---------|-----------|-------------|--------|
| [gfapy](https://github.com/ggonnella/gfapy) | [GitHub](https://github.com/ggonnella/gfapy) | Implements GFA1 and GFA2 parsing and scalable exploration of graphs in Python. | |
| [gfagraphs](https://github.com/Tharos-ux/gfagraphs) | [GitHub](https://github.com/Tharos-ux/gfagraphs) | Implements rGFA and GFA1 parsing and editing of graphs in Python. | |
| [graphanalyzer](https://github.com/sablokgaurav/graphanalyzer) | [GitHub](https://github.com/sablokgaurav/graphanalyzer) | A python package to read and analyze the PAF and the GFA files for the graphs. | |
| [theseus](https://github.com/albertjimenezbl/theseus-lib) | [GitHub](https://github.com/albertjimenezbl/theseus-lib) ([preprint](https://www.biorxiv.org/content/10.64898/2026.02.12.705572v1)) | A fast and optimal sequence to graph alignment library and non-greedy implementation | |

# Tutorials and reviews

* [INRA_pangenomes:tutorial](https://pangenome-hackathon-genotoul-bioinfo-11d6d4f47ac33734abfa2a1377.pages.mia.inra.fr/pages/tutorial_pangenome_graph/) 2024 - Nice pangenome glossary and tutorial
* [Bao_2025](https://www.cambridge.org/core/journals/quantitative-plant-biology/article/complexity-welcome-pangenome-graphs-for-comprehensive-population-genomics/B2DD25F2FD0B4CB91D238DFD2257E7FA)[ A 2025 review on pangenomics]
* [Bocs_2026](https://peercommunityjournal.org/articles/10.24072/pcjournal.781/) A review of what is currently possible in pangenomics, and what tools and formats are really missing.

# Other lists of pangenome tools

* [Practical Pangenome Graphs](https://pangenome.github.io/)
* [awesome-genome-visualization](https://cmdcolin.github.io/awesome-genome-visualization/) - specifically tools tagged with [Graph](https://cmdcolin.github.io/awesome-genome-visualization/?latest[...]
* [awesome_pangenomes_inrae](https://forge.inrae.fr/get-a-pan/awesome_pangenome_in_inrae)

# Data

| Library | Repository | Description | Status |
|---------|-----------|-------------|--------|
|Human pangenomics|https://github.com/human-pangenomics|Human pangenomics collection on github||

# Contributions

Is something missing? Contributions are welcome, please make PRs to main or write an issue with a link. 

# Citations 

This is not "published" in an academic journal, but you can cite it via the Zenodo DOI at the top if you like.
