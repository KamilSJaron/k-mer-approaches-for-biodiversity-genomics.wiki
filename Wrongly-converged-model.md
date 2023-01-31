Models are not perfect and can wrongly converge under several circumstances. In this tutorial we'll go over a few different examples of a model wrongly converging and possible explanations. 

First up, we have the sycamore maple tree (Acer pseudoplantanus), sequenced as part of the Darwin tree of life project (https://tolqc.cog.sanger.ac.uk/darwin/dicots/Acer_pseudoplatanus/#spectra). 

This k-mer spectra was taken from the above website. There are a few red-flags with this spectra that might indicate poor convergence. 
First of all, the sequencing itself was done with PacBio hifi, which has notoriously low error rates. However, this spectrum has extremely high (0.447%) expected error. 

![drAcePsed1 k31_transformed_linear_plot](https://user-images.githubusercontent.com/43171649/215811915-df3e2bfd-d1cb-4cfb-aab6-3ae99d9907e2.png)

Additionally, we can visually assess the error model fit (highlighted in orange) and can see that it does not align well with the actual data (the blue bars). 

We can test if there is a better fit by forcing the model to use the first peak (at ~10x coverage) as the heterozygous peak. 

TODO: Find the actual spectra. Then we can re-do some of these genomescope plots with different parameters. 


Additionally, this spectra of the Garden Bumblebee (Bombus hortorum) from the Darwin Tree of Life project (https://tolqc.cog.sanger.ac.uk/darwin/insects/Bombus_hortorum/) shows us one of the common problems with kmer spectra. When there is very little heterozyosity, the model is not able to differentiate between the homozygous or heterozygous peaks. In this case, the genomescope model predicted 14.6% heterozygosity, which is an unlikely high rate of heterozygosity. 

![iyBomHort1 k31_linear_plot](https://user-images.githubusercontent.com/43171649/215811818-e10026b1-4ae7-4d78-bdb1-15f1562ddf01.png)


However, we can adjust the parameters to treat this main peak as the homozygous peak, rather than the heterozygous peak, and are able to see that this is in fact a highly inbreed sample. 

TODO: Find the actual spectra. 
