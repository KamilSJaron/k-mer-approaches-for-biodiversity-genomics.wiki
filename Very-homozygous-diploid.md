Models are not perfect and sometimes can wrongly converge under several circumstances. One of them is when there is only one prominent peak. The Garden Bumblebee (_Bombus hortorum_) [sequenced by the Darwin Tree of Life project](https://tolqc.cog.sanger.ac.uk/darwin/insects/Bombus_hortorum/) demonstrates nicely this very common problem of model convergence when fit to a very homozygous kmer spectra. 

Let's do a default genomescope run on the bumblebee sample:

```
genomescope.R -i iyBomHort1.hist.txt -o bumble_default
```

It will generate the following model:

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

This is more like it, right? 

### What's next

Let's keep looking at other examples...

👆 Go back to [[Table of Content|home#table-of-content]]

👉 ⚒ Fit some [[highly heterozygous diploid]] genome models of notorious organisms.

👉 📖 Read about [[Characterization of polyploid genomes using k mer spectra analysis]]


