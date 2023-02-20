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

This isn't terribly exciting output, however, when we run it through genomescope to build a genome model we can build this more informative plot. This will be discussed in the "simple diploid" example, and is where things start to really get fun! 

To be clear, there are other kmer counting sofwares availble, such as jellyfish. The main point is to obtain the kmer counts and the resulting histogram. It is this histogram that is used for genome modeling. 

Should contain all major software choices:
 https://kamilsjaron.github.io/posts/2021/12/2021-12-14-testing-fastk-on-a-difficult-genome/