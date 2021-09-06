Many species show exciting karyotype variations - sex chromosomes differ between sexes, germ-line restricted chromosomes differ between somatic and the germ-line cells, accessory (B) chromosomes differ between different lineages or populations. 

TODO: pointer for reading why it's exciting

TODO: figure out how to explain the best what kind of seq can be compared to extract chromosome/segment specific DNA.

This technique applied for any ploidy different...

Thanks to the karyotype differences between 

separate chromosomes by comparison of sequencing libraries. We will show how sequencing libraries can be compared, how we can identify k-mers belonging to individual chromosomes or subgenomes.

## 1. Building and plotting 2d k-mer spectra

```
kat plot density <matrix_file>
```

## 2. Extracting k-mers matching certain criteria

Isolation of kmers that correspond to X, L or autosomes respectively. For 27-mers the coverage thresholds could be

```
A
 - 125 < head   < 175
 - 80  < testes < 140
X
 - 50  < head   < 100
 - 60  < testes < 100
L
 - head < 5
 - 10 < testes # this might be too stringent
```

Practically it will require using KMC to dump the k-mers in alphabetical order (specify L=5 as we don't need all the error kmers). Then to write a python parser that reads the two files simultaneously and merges the coverage information as

```
kmer	testes	head
ATTCAT	54	72
AGCGGC  24	1
...
```

with this then it will be quite straightforward to sub-select sets described above.

#### actually doing it

Extract dumps of kmers using [kmc](https://github.com/refresh-bio/KMC).
conda activate default_genomics

### build kmer db

```
qsub -cwd -N kmc_heads -V -pe smp64 20 -b yes 'L=5; U=175; SCRATCH=/scratch/$USER/$JOB_ID/; mkdir -p $SCRATCH/tmp data/L-X-A-kmers/kmer_db; kmc -k27 -t20 -m64 -ci$L -cs$U data/L-X-A-kmers/raw_reads/bamfilter.head2.clc.mar29.scop.head2.vs.scop.clc.sorted.bam.InIn.fq.gz $SCRATCH/head_kmer_counts $SCRATCH/tmp && mv $SCRATCH/head_kmer_counts* data/L-X-A-kmers/kmer_db'
```

### generate alphabetically sorted dump of kmers and their coverages

```
qsub -cwd -N kmc_dump_heads -V -pe smp64 20 -b yes 'L=5; U=175; SCRATCH=/scratch/$USER/$JOB_ID; mkdir -p $SCRATCH; kmc_tools transform data/L-X-A-kmers/kmer_db/head_kmer_counts -ci$L -cx$U dump -s $SCRATCH/head_k27.dump && mv $SCRATCH/head_k27.dump data/L-X-A-kmers/kmer_db'
and the same for testes
qsub -cwd -N kmc_testes -V -pe smp64 20 -b yes 'L=5; U=175; SCRATCH=/scratch/$USER/$JOB_ID/; mkdir -p $SCRATCH/tmp data/L-X-A-kmers/kmer_db; kmc -k27 -t20 -m64 -ci$L -cs$U data/L-X-A-kmers/raw_reads/bamfilter.testes.clc.mar29.scop.testes.vs.scop.clc.sorted.bam.InIn.fq.gz $SCRATCH/testes_kmer_counts $SCRATCH/tmp && mv $SCRATCH/testes_kmer_counts* data/L-X-A-kmers/kmer_db'
qsub -cwd -N kmc_dump_testes -V -pe smp64 20 -b yes 'L=5; U=175; SCRATCH=/scratch/$USER/$JOB_ID/; mkdir -p $SCRATCH; kmc_tools transform data/L-X-A-kmers/kmer_db/testes_kmer_counts -ci$L -cx$U dump -s $SCRATCH/testes_k27.dump && mv $SCRATCH/testes_k27.dump data/L-X-A-kmers/kmer_db'
```

merge the two kmer dumps into one. Using a python script.

```
qsub -cwd -N dump_merging -V -pe smp64 1 -b yes 'SCRATCH=/scratch/$USER/$JOB_ID/; mkdir -p $SCRATCH; ./scripts/kmer-assigment-of-L-X-A/merge_two_dumps.py data/L-X-A-kmers/kmer_db/head_k27.dump data/L-X-A-kmers/kmer_db/testes_k27.dump > $SCRATCH/merged_k27.dump && mv $SCRATCH/merged_k27.dump data/L-X-A-kmers/kmer_db/; rmdir $SCRATCH'
```

This will take approximatelly an hour and half. If that works out I can use simply the threshold up there to create fasta files with A/X/L kmers. Using the treshold above we generate kmer fasta files using another python sript
qsub -cwd -N sort_out_kmers -V -pe smp64 1 -b yes 'scripts/kmer-assigment-of-L-X-A/dump2fasta.py data/L-X-A-kmers/kmer_db/merged_k27.dump'


## 3. Matching k-mers to a genome


map kmers to the assembly (using this approach) and using `scripts/kmer-assigment-of-L-X-A/bams2kmer_tab.py` script she got the table of number of L/X/A kmers assigned to each scaffold

```
data/L-X-A-kmers/mapping/table_of_mapped_kmers_spades.tsv  # Illumina assembly
```

## 4. Matching k-mers to sequencing reads

- cookie cutter?
- matching kmers directly

## 5. Comparing mapping based and k-mer approaches

not sure about this section yet