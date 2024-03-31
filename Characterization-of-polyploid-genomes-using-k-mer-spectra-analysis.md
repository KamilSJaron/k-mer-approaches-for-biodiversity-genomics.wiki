Autoploids, and in this case specifically autotetraploids, have multiple copies of the same genome. This can happen when the genome doubles, and in the case of autotetraploids, there will be four copies of the genome. This differs from an allotetraploid (see the next tutorial), which is formed by two species hybridizing. 

These two different polyploid events have distinct k-mer profiles. Take a look at these two histograms. Which to you think is an autotetraploid and which do you think is an allotetraploid? 

![](https://user-images.githubusercontent.com/43171649/220228844-be320db3-c1ca-45ff-a5b2-0b17ab8fd7c3.png)

## Ploidy estimation (k-mer spectra indications, smudgeplot)

- Lecture on YouTube: [What's behind GenomeScope and Smudgeplot?](https://www.youtube.com/watch?v=nJ2HVMlfsRE&list=PL-_gg7O4EMWbFLTdqr501tjNJ1xq43BqA&index=10)

A short GenomeScope recap included within the introduction to Smudgeplot.

**explanation**

Sometimes, k-mer spectra is hard to read, figuring out which peak is which can be difficult. That is the reason why we developed [smudgeplot](https://github.com/KamilSJaron/smudgeplot) - a tool that searches for all the unique k-mer pairs that differ in one nucleotide only. These are a mixed bag of pairs from heterozygous loci, and slightly diverged duplications. The pairs are then ploted on 2d density plot, with sum of their coverages as one axis and ratio as the other. The k-mer pairs of different ploidies will then project on different places as shown on the following diagram (lambda is the 1n coverage)

![smudgeplot_diagram](https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41467-020-14998-3/MediaObjects/41467_2020_14998_Fig7_HTML.png?as=webp)

### What's next

👆 Go back to [[Table of Content|home#table-of-content]]

👉 ⚒ Check out an example with an autotetraploid! [[Autotetraploid]].

👉 📖 Read about modeling with k-mer spectra here [[Genome modeling as a quality control]]
