In the easiest case, the genome to be modeled is diploid, meaning it only contains two haplotypes. Humans fall into this category, as long as you ignore sex chromosomes in males. 

This tutorial expects that you have the following installed:

  - KMC 

The first step assumes that you already have obtained the raw sequencing reads and determined that the species you are working with is diploid. One way to establish ploidy is through smudepairs (see: ). 

As an example, we can look at D. melanogaster. The original sequencing reads were obtained from NCBI (SRR9969842) and are from a female fruit fly that was sequenced with PacBio HiFi. 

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


To be clear, there are other kmer counting sofwares availble, such as jellyfish. The main point is to obtain the kmer counts and the resulting histogram. It is this histogram that is used for genome modeling. 

Now that we have our kmer histogram in this file SRR9969842.21.kmc.hist we can start modeling! 
If you don't want to download the raw reads, you can download a copy of the kmer histogram here: TODO

Next we can use genomescope to plot the histogram and help us model the genome. 

```
Rscript genomescope.R -i SRR9969842.21.kmc.hist -o SRR9969842_GS_OUT -k 21
```

Here, we use the default genomescope settings, and specify -k as 21 (since we used 21-mers for KMC as well). 

The command line output should look like this: 
<img width="1027" alt="Screen Shot 2023-01-27 at 11 08 24" src="https://user-images.githubusercontent.com/43171649/215133961-ac80895f-4852-4afe-ab5c-22dda54d5f8c.png">

Indicating that the heterozygosity is roughly 0.6% with very little error and a genome length of 133,033,813bp. 
In the output directory we have more information and plots. 

![linear_plot](https://user-images.githubusercontent.com/43171649/215135182-a699381e-ee2b-404c-a1fa-986ff2c2e6f3.png)

