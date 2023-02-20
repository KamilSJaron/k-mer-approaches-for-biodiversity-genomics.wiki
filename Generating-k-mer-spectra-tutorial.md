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

This isn't terribly exciting output, however, when we run it through genomescope to build a genome model we can build this more informative plot. 

```
histo=$SAMPLE.21.kmc.hist
output= $SAMPLE_gs_out
Rscript genomescope.R -i "$histo" -o "$output" -k 21
```

![linear_plot](https://user-images.githubusercontent.com/43171649/220204145-be92c0fd-7c89-4deb-9aad-87cbc2261aa4.png)

Later tutorials will go into more detail about how to interpret this plot and also how to build it by hand. But for now, you can observe that there is an estimated genome size, estimated heterozygosity, estimated error, etc. 

There are a few parameters in the above example that I'll highlight as especially important. First of all, the -k parameter (in this case set to 21) is the length of k used by KMC. Picking a perfect value of k is not within the scope of this tutorial, but thankfully this theoretically shouldn't matter too much when modeling the genome. That's why we provide the model with the length of k when we run genomescope. On a practical note, the value of k does slightly change the results, but you can think about why that is on your own time. To show how changing k can slightly alter the estimates we can re-run the same test as above, but this time with k=16, and then again with k=31. 

With k=16, we end up with a kmer profile like this:
![linear_plot](https://user-images.githubusercontent.com/43171649/220204731-f1a10ba4-5507-4858-82fe-ae9cf9614800.png)

And with a k=31, we end up with a kmer profile like this: 
![linear_plot](https://user-images.githubusercontent.com/43171649/220205163-4608ea34-5e1b-4d50-b3ec-f2e158005a35.png)

That's not too different, right? I agree. These all give relatively similar estimates. Not the same, but similar. 

Another parameter that does impact the modeling is the maximal counter value (-cx with KMC). This is roughly equivalent to truncating the histogram at that value. Smaller -cs values can have a pretty dramatic impact on genome modeling. To see this, lets try re-running KMC with a much smaller value (-cs100). 

```
SAMPLE=SRR9969842
mkdir -p tmp

ls "$SAMPLE".fasta > FILES
kmc -k21 -t24 -m96 -ci1 -cs100 -fa @FILES $SAMPLE.21.cs100.kmc tmp/

kmc_tools transform $SAMPLE.21.cs100.kmc histogram $SAMPLE.21.cs255.kmc.hist -cx255

histo=$SAMPLE.21.cs100.kmc.hist
output= $SAMPLE.cs100_gs_out
Rscript genomescope.R -i "$histo" -o "$output" -k 21

```

The output of the above looks like this: 
![linear_plot](https://user-images.githubusercontent.com/43171649/220206262-b795e864-be49-4ea6-808b-2602f021573a.png)

The differences weren't quite as dramatic as I'd hoped, but you can still see that the genome size estimate decreases by over 16mbp. This would be even more evident with a more repetitive genome. 

Why would you ever want to truncate the .hist file?? Because it makes the file smaller and speeds up the modeling. All valid reasons, but I think it's worth a few extra seconds and a little bit more space for more accurate genome models. 

To be clear, there are other kmer counting sofwares availble, such as jellyfish. The main point is to obtain the kmer counts and the resulting histogram. It is this histogram that is used for genome modeling. 

Should contain all major software choices:
 https://kamilsjaron.github.io/posts/2021/12/2021-12-14-testing-fastk-on-a-difficult-genome/