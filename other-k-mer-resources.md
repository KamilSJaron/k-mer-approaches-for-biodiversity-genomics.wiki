## Software

### K-mer counters

- [KMC](https://github.com/refresh-bio/KMC): a faster and versatile k-mer counter
- [KAT](https://github.com/TGAC/KAT): k-mer counting and comparison tool, capable of comparing multiple libraries.
- [khmer](https://khmer.readthedocs.io/en/latest/): probabilistic k-mer counting data structure, a compressible De Bruijn graph representation, De Bruijn graph partitioning, and digital normalization.
- [Jellyfish](https://github.com/gmarcais/Jellyfish): very easy to operate, but certainly not the fastest k-mer counter out there
- [FASTK](https://github.com/thegenemyers/FASTK): Presumably the fastest counter, but it is unable to count repetitive kmers; using a workaround and modified version of genomescope called [Genomescope.FK](https://github.com/thegenemyers/GENESCOPE.FK) the genome size estimates are still in the right ballpark.

### Kmer spectra analysis tools

- [GenomeScope](https://github.com/tbenavi1/genomescope2.0) - a kmer spectra analysis tool suited for polyploids as well
- [tetramer](https://github.com/hannesbecher/shiny-k-mers) - fitting pamaters to k-mer spectra of allotetraploids
- [findGSE](https://academic.oup.com/bioinformatics/article/34/4/550/4386918?login=true) - an alternative model for fitting genome sizes

### QC of genome assembly

- [KAT](https://github.com/TGAC/KAT) - KAT can plot the k-mer spectra with colouring by the frequency of the given k-mer in assembly, which is a very smart way how to inspect collapses of paralogs and duplicates.
- [Merqury](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-020-02134-9) - Just like KAT but also made for trio data and coloring the assembly by the maternal and paternal contribution

## Learning materials

### General

- [Rob Edwards' video introduction to concept of k-mers](https://www.youtube.com/watch?v=DyZvATM9Hr8)
  - it's mostly in the context of genome assembly
- [Bernardo Clavijo's introduction to k-mer counting](https://bioinfologics.github.io/post/2018/09/17/k-mer-counting-part-i-introduction/)

### Taxonomy
- [A post about k-mers - this time for taxonomy!](http://ivory.idyll.org/blog/2017-something-about-kmers.html)
  - partially based on [k-mers and sourmash](https://github.com/ngs-docs/angus/blob/2017/kmers-and-sourmash.md)
