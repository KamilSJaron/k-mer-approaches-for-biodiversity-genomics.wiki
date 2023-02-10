Models are not perfect and can wrongly converge under several circumstances. In this tutorial we'll go over a few different examples of a model wrongly converging and possible explanations. 

First up, we have the sycamore maple tree (Acer pseudoplantanus), [sequenced as part of the Darwin tree of life project](https://tolqc.cog.sanger.ac.uk/darwin/dicots/Acer_pseudoplatanus/#spectra). You can take a look at the default GenomeScope model from the linked tolqc webpage:

![drAcePsed1 k31_transformed_linear_plot](https://user-images.githubusercontent.com/43171649/215811915-df3e2bfd-d1cb-4cfb-aab6-3ae99d9907e2.png)

1. **There are a few red-flags with this spectra that might indicate poor convergence.** Can you spot them?

<details> 
  <summary>What's wrong with the model? </summary>

First of all, the sequencing was done with PacBio HiFi, which has notoriously low error rates. However, this spectrum has extremely high (0.447%) expected error. Additionally, we can visually assess the error model fit (highlighted in orange) and can see that it does not align well with the actual data (the blue bars). 
</details>


2. **Fit a better model**

We can test if there is a better fit by helping the model to converge on the first peak (at ~10x coverage) as the (1n) heterozygous peak. The k-mer spectra is available [here](https://drive.google.com/file/d/14GcXaMraKJyAnIsyfwt0pabxfO5Yx-ri/view?usp=share_link), assuming you have [[GenomeScope installed|https://github.com/KamilSJaron/oh-know/wiki/Installation-of-the-kmer_tools-conda-evironment]].


<details> 
  <summary> Check which options of GenomeScope (`genomescope.R --help`) make sense to tweak and try to fit the model with different parameters.  </summary>

The first thing to try is to specify a prior (`-l`) that would be approximately what we would expect.

```bash
genomescope.R -i drAcePsed1.k31.hist.txt -o drAcePsed1_genomescope_l10 -l 10 -n drAcePsed1
```

In a majority of cases it works. It did not this time.

![drAcePsed1_linear_plot](https://user-images.githubusercontent.com/8181573/218090403-06264eee-9ee3-4111-bb0b-456eb7067594.png)

While, the model did converge on the right coverage, by default it excludes some of the low, coverage k-mers that caused that the errors are overestimate in expense of underestimated heteoryzogisity.

</details>
 

TODO: Katie, please check you can reproduce this.
TODO: add there solution with less rounds that would actually fit it well


Additionally, this spectra of the Garden Bumblebee (Bombus hortorum) from the Darwin Tree of Life project (https://tolqc.cog.sanger.ac.uk/darwin/insects/Bombus_hortorum/) shows us one of the common problems with kmer spectra. When there is very little heterozyosity, the model is not able to differentiate between the homozygous or heterozygous peaks. In this case, the genomescope model predicted 14.6% heterozygosity, which is an unlikely high rate of heterozygosity. 

![iyBomHort1 k31_linear_plot](https://user-images.githubusercontent.com/43171649/215811818-e10026b1-4ae7-4d78-bdb1-15f1562ddf01.png)


However, we can adjust the parameters to treat this main peak as the homozygous peak, rather than the heterozygous peak, and are able to see that this is in fact a highly inbreed sample. 

TODO: Find the actual spectra. 
