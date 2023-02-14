Models are not perfect and can wrongly converge under several circumstances. In this tutorial we'll go over a few different examples of a model wrongly converging and possible explanations. 

### Bumblebee

First up, the Garden Bumblebee (_Bombus hortorum_) [sequenced by the Darwin Tree of Life project](https://tolqc.cog.sanger.ac.uk/darwin/insects/Bombus_hortorum/) shows us one very common problem of model convergence when fit to a very homozygous kmer spectra. 

The default genomescope run on the bumblebee sample

```
genomescope.R -i iyBomHort1.hist.txt -o bumble_default
```

generates this model.

![iyBomHort1 k31_linear_plot](https://user-images.githubusercontent.com/43171649/215811818-e10026b1-4ae7-4d78-bdb1-15f1562ddf01.png)

<details> 
  <summary>1. What do you think is wrong with this model? </summary>

When there is very little heterozyosity, the model is not able to differentiate between the homozygous or heterozygous peaks. In this case, the genomescope model predicted 14.6% heterozygosity, which is an unlikely for any organism, especially given it is a hymenopteran genome. Second, this would be an extremely large bumblebee genome, unexpected genome size estimates are also a red flag. Whatever genome we analyse, it's always very useful to have expectations.

</details>

We can adjust the parameters to treat this main peak as the homozygous peak, rather than the heterozygous peak, and are able to see that this is in fact a highly inbred sample. 

2. Download [this k-mer spectrum](https://drive.google.com/file/d/1hCXgvEgFCEIRwGm0k9Kf5op3JYs7D1BC/view?usp=share_link) and fit a model.

<details> 
  <summary>Can you specify a coverage prior to the model so it converges right? Coverage prior is specified by the parameter `-l`. </summary>

```
genomescope.R -i iyBomHort1.hist.txt -l 40 -o bumble_l40
```
</details>

![linear_plot](https://user-images.githubusercontent.com/8181573/218783469-b7ffbcc9-8dcb-491a-9d3d-a87dbefb9d5c.png)

This is more like it.

### Mercurialis

The second example is _Mercurialis_, a nice plant from the spurge family with the monoploid genome size expected to be around 600Mbp. When the genome was [originally published](https://academic.oup.com/genetics/article/214/4/1121/5930543), it contained the default GenomeScope run as follow

![mecurialis_linear_plot](https://user-images.githubusercontent.com/8181573/218790297-b3f72fb1-c7f6-4f0a-b3e8-8fb5a314a3de.png)


<details> 
  <summary>1. What do you think is wrong with this model? </summary>

What happened here is a different story to the bumblebee - the models struggles to converge, because the error, heterozygous and homozygous peaks are blended.

</details>
 
TODO: add later

### Acer pseudoplantanus

The final, and the most complex example is the sycamore maple tree (Acer pseudoplantanus), also [sequenced as part of the Darwin tree of life project](https://tolqc.cog.sanger.ac.uk/darwin/dicots/Acer_pseudoplatanus/#spectra). You can take a look at the default GenomeScope model from the linked tolqc webpage:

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

```
genomescope.R -i drAcePsed1.k31.hist.txt -o drAcePsed1_genomescope_l10_round1 -l 10 --num_rounds=1 -n drAcePsed1
```

![drAcePsed1_linear_plot](https://user-images.githubusercontent.com/8181573/218800959-5a52b717-fc0f-41f6-913a-d36a9e23dbfc.png)


This model looks virually a lot better, but... That's not really the ploidy of tetraploid we would expect.

```
genomescope.R -i drAcePsed1.k31.hist.txt -o drAcePsed1_genomescope_l10_round1_p4 -l 10 --num_rounds=1 -p 4 -n drAcePsed1
```

![drAcePsed1_linear_plot](https://user-images.githubusercontent.com/8181573/218801000-7ded6b52-7c1b-4c21-9718-767e5d04a3fb.png)


</details>
 

TODO: Katie, please check you can reproduce this.


