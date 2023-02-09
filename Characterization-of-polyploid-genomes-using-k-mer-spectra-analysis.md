

## 6. Ploidy estimation (k-mer spectra indications, smudgeplot)

- Lecture on YouTube: [What's behind GenomeScope and Smudgeplot?](https://www.youtube.com/watch?v=nJ2HVMlfsRE&list=PL-_gg7O4EMWbFLTdqr501tjNJ1xq43BqA&index=10)

A short GenomeScope recap included within the introduction to Smudgeplot.

**explanation**

Sometimes, k-mer spectra is hard to read, figuring out which peak is which can be difficult. That is the reason why we developed [smudgeplot](https://github.com/KamilSJaron/smudgeplot) - a tool that searches for all the unique k-mer pairs that differ in one nucleotide only. These are a mixed bag of pairs from heterozygous loci, and slightly diverged duplications. The pairs are then ploted on 2d density plot, with sum of their coverages as one axis and ratio as the other. The k-mer pairs of different ploidies will then project on different places as shown on the following diagram (lambda is the 1n coverage)

![smudgeplot_diagram](https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41467-020-14998-3/MediaObjects/41467_2020_14998_Fig7_HTML.png?as=webp)

