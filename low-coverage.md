This type of kmer analysis is based on the number of times different k-mers occur in a set of sequencing reads. But in order to accurately estimate features based off of the kmer counts, we need pretty good coverage. Exactly how good is pretty good depends on both the specific sample characteristics and the sequencing technology. For example, a higher sequencing error rate means we need higher coverage to compensate. Higher ploidy also requires higher coverage to distinguish the many different peaks. 

As a general rule, about 15x coverage of the haploid genome is sufficient. 

Here we have an example from the Darwin Tree of Life database, of the Agriotes lineatus insect (https://tolqc.cog.sanger.ac.uk/darwin/insects/Agriotes_lineatus/). When we initially look at the kmer spectra it appears we have the recommended 15x coverage. However, the model is clearly not fitted properly and we cannot distinuish any peaks. 

![icAgrLine1 k31_linear_plot](https://user-images.githubusercontent.com/43171649/215805445-ef37e9bd-6a61-444c-893f-71f0b27f9ba8.png)

By examining the transformed plot, where the y-axis is frequency*coverage rather than just frequency, we can see that this sample actually has far less coverage than was initially visible. 

![icAgrLine1 k31_transformed_linear_plot](https://user-images.githubusercontent.com/43171649/215805586-365d5eed-e7a8-40d1-8062-64dab5fae430.png)

The first defined peak occurs at ~7x coverage, which is likely not enough to clearly distinguish the heterozygous and homozygous kmer peaks. 

