In the easiest case, the genome to be modeled is diploid, meaning it only contains two haplotypes. Humans fall into this category, as long as you ignore sex chromosomes in males. In the later sections we will consider more complicated cases, but for now, let's go through simple diploid cases we know a lot about.

### Fruit fly

TODO: add this histogram to google dive and link it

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

### Human

TODO: Katie, can you make a nice human histogram too?