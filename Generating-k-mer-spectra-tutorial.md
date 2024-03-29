Choice of a k-mer counter is somewhat arbitrary, but there might be a good reason to chose one over the other. Some of them are easy to use, some are very very fast, some allow more detailed investigation of repetitiveness and some created a good compromise between speed and purposeful k-mer spectrum.

If you want to know details about speed of individual k-mer counters, check this [benchmarking blogpost](https://kamilsjaron.github.io/posts/2021/12/2021-12-14-testing-fastk-on-a-difficult-genome/
), but in general, FastK and KMC are very fast, but a bit harder to use. Jellyfish is in comparison to them a bit slow, but very much plug nad play. Both FastK and KMC are a lot more powerful and if you have more specific k-mer tasks, you might want to use one of the more advanced tools.

### FastK

```
FastK -v -t1 -k17 -M120 -T4 data/Pvir1/raw_reads/* -Ndata/Pvir1/FastK_Table
Histex -G data/Pvir1/FastK_Table | GeneScopeFK -o data/Pvir1/GenomeScopeFK/ -k 17
```

### KMC 

The first step assumes that you already have obtained the raw sequencing reads  

As an example, we can look at D. melanogaster. The original sequencing reads were obtained from NCBI (SRR9969842) and are from a female fruit fly that was sequenced with PacBio HiFi. As of the writing of this, the reads can be obtained from this link: https://www.ncbi.nlm.nih.gov/sra/SRR9969842. 

In order to get a kmer histogram of the sequencing data, we can run KMC:

```
SAMPLE=SRR9969842
mkdir -p tmp

ls "$SAMPLE".fasta > FILES
kmc -k21 -t24 -m96 -ci1 -cs1000000 -fa @FILES $SAMPLE.21.kmc tmp/

kmc_tools transform $SAMPLE.21.kmc histogram $SAMPLE.21.kmc.hist -cx1000000
``` 

The output from the above commands should look like this: 

<img width="667" alt="Screen Shot 2023-01-27 at 10 57 22" src="https://user-images.githubusercontent.com/43171649/215130686-bfbfa553-89df-42c6-ba1d-e71c4bcc0bfe.png">

We can look at the histogram file that was generated with the KMC transform command: 

![Screen Shot 2023-02-20 at 17 30 07](https://user-images.githubusercontent.com/43171649/220207468-8b00028a-f7b0-4162-8487-43e40c1bd7d3.png)

The first column is the coverage, that is how many times a kmer is seen in the set of reads. The second column is the number of kmers that occur that many times. In this case, there are 10693844 kmers that only occur once. As we'll get into later, this is probably because these kmers overlap an error. But for now, just know that this *.hist format should contain two columns, with the coverage in the first column and the frequency in the second. 

This isn't terribly exciting output, however, when we run it through genomescope to build a genome model we can build this more informative plot. This will be discussed in the "simple diploid" example, and is where things start to really get fun! 

To be clear, there are other kmer counting sofwares availble, such as jellyfish. The main point is to obtain the kmer counts and the resulting histogram. It is this histogram that is used for genome modeling. 

### Jellyfish

Jellyfish is probably the easiest k-mer to set up and use. It is fairly old, but the performance is not bad, if you have only a few small genomes and if you know that all you want is a k-mer histogram, it might be just the right tool for you. Just like other tools, Jellyfish is available via conda

```
conda install -c bioconda jellyfish # or mamba
```

You create a jellyfish database of k-mers. You want canonical k-mers (`-C`) and you need to specify the lenght of `k` (parameter `-m`). For jellyfish you need to specify the initial hash size to a large number (`-s`) and the number of threads (`-t`). The rest are all the reads for the database and the output database name (`-o`). The k-mer histogram part is then fairly intuitive.

```
jellyfish count -C -m 21 -s 1000000000 -t 8 *.fastq -o kmer_counts.jf
jellyfish histo kmer_counts.jf > kmer_k21.hist
```

---


💡 You can reduce the size of k-mer histogram files if you remove all the lines with 0 frequency. That can be easily done with basic bash commands

```
awk '{ if ($2 != '0') { print $0}  }' kmer_k21.hist > kmer_k21_reduced.hist
```

### What's next
Now that we know how to build histograms with a bunch of tools, let's try to interpret them and extract as much information about our genomes as we can from them. We can do that by fitting genome models into our datasets in the next sections.

👆 Go back to [[Table of Content|home#table-of-content]]

👉 📖 Read about modeling with k-mer spectra here [[Basics of genome modeling]]
