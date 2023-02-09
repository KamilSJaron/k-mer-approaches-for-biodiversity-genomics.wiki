## 4. Fitting genomescope models

This is a follow-up tutorial to the [Introduction to K-mer spectra analysis](Introduction-to-K-mer-spectra-analysis).

**resources needed**

This tutorial expect following software to be installed:
 - [GenomeScope 2.0](https://github.com/tbenavi1/genomescope2.0)

If you use conda, you can follow this [tutorial how to make a conda environment](Installation-of-the-kmer_tools-conda-evironment) that includes all the software needed in this section.

---

Probably the easiest way to get a feel for fitting genomescope models is to go through multiple k-mer histograms and fit those models. We have collected histograms of several species in a collection you can download from following url.

```bash
wget https://github.com/KamilSJaron/oh-know/blob/main/data/data_for_genomescope.tar.gz
tar -xzvf data_for_genomescope.tar.gz
```

There histograms are showing various patterns and problems of wrongly fitted models, some of the common pitfalls are explained in the lecture introducing this section.

- Lecture on YouTube: [Using K-mers for genome characterization](https://youtu.be/Ugg0bE6bmEo?list=PL-_gg7O4EMWbFLTdqr501tjNJ1xq43BqA&t=113)

Now, let's fit all the genomescope models. If you are not sure how to go about it, see the [crayfish example bellow](Characterization-of-genomes-using-k-mer-spectra-analysis#crayfish). If you manage to fit the models 1. - 8., check also the bunch of pretty messed up k-mer spectra of nematodes in the `funky_nematodes` direcotry.

1. Begonia
2. Bombina
3. Cape Bees
4. Crayfish
5. Mercurialis
6. Springtails
7. Stick insects
8. Strawberry
9. BONUS Funky nematodes

## Where to go next

You can check our guest lecture: [allo or auto ploid? What do I expect my kmer spectra look like?](https://youtu.be/lk2bTe_zAtE) by Hannes Becher to see other approaches how to fit models to a k-mer spectrum.
