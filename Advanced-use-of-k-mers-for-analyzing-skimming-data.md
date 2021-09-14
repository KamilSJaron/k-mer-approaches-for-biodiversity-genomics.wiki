
# 1. Using MISA for mixed genome skim analyses 

**Installation:** We installed MISA in day one. Please refer back to those instructions. 

We will now place a mixed individual (a known hybrid called *Saccharomyces pastorianus*) onto the tree using a double-placement tool called MISA. 

~~~bash
cd skmer-tutorial
mkdir mix-query
cp genomes/Saccharomyces_pastorianus/GCA_001515485.2_Saccharomyces_pastorianus_Weihenstephan_34_70_chromosomes_assembly_1.0_genomic.fna mix-query/Saccharomyces_pastorianus.fna

# Run Skmer
skmer query -t mix-query/Saccharomyces_pastorianus.fna library/
# Convert output to .tsv file
convert_to_tsv.sh dist-saccharomyces_pastorianus.txt > dist-saccharomyces_pastorianus.tsv

# Run MISA for phylogenetic double placemet
run_misa.py -d dist-saccharomyces_pastorianus.tsv -t backbone-fastme.tre -o mixed-output.jplace


# Check the output versus correct mixture:
guppy tog mixed-output.jplace
cat genomes/Saccharomyces_pastorianus/things.txt
nw_display mixed-output.tog.tre
cd ..
cd ..
~~~

You will see the following beautiful result. 

![](https://github.com/smirarab/tutorials/raw/master/pastorianus.png)
* Top: the full reference tree before removing Saccharomyces cerevisiae. The Two blue branches are known constituents of *Saccharomyces pastorianus*. 
* Bottom: Results of placement of *Saccharomyces pastorianus* on the tree after removing Saccharomyces cerevisiae. 

# 2. Repeat Spectra and better coverage estimates

## Installation
~~~bash
module load Jellyfish/2.3.0-GCC-9.3.0
# Note, you may need to swap GCC. Go down the rabbit hole

module load seqtk/1.3-GCC-9.3.0

python3.9 -m pip install gurobipy
# after you install gurobipy package using pip as described above, you need to set up the license; they have free academic license; see https://www.gurobi.com/documentation/9.1/quickstart_mac/creating_a_new_academic_li.html#subsection:createacademiclicense

git clone https://github.com/shahab-sarmashghi/RESPECT.git
cd RESPECT
python3.9 setup.py install
cd ..
~~~

## Running RESPECT

Prepare input
~~~bash 
mkdir respect 
mkdir inputs
## link to both skims and genomes here
ln -s ../../skims/nonhybrids/Saccharomyces_*fq ../../skmer-tutorial/nonhybrids/*fna .
cd ..
~~~

Now run the method:

~~~bash
respect -d inputs/ -N 100
~~~

Look at the summary of results and note the high level of accuracy comparing to genomes

~~~bash
### Examine genome length estimates
column -t estimated-parameters.txt|sort -k1

### And examine repeat spectra
cat estimated-spectra.txt |sort -k1|column -t
cd ..
~~~


# 4. Contamination filtering

There are two ways to remove contamination: 

* inclusion filters when you know what you are looking for and you have a reference genome. 
    * Here, you can use any tool, like blast, bowtie, etc. 
* exclusion filters when you do not know what to exactly look for but you know what you do not want (e.g., bacteria)
    * We typically use one of two tools: 
        * [CONSULT](https://github.com/noraracht/CONSULT)
        * [Kraken-II](https://github.com/DerrickWood/kraken2/wiki/Manual)
    * Both are computationally intensive; so we will skip demo. 

## Exclusion filters
We have bacterial/archaeal libraries available for both CONSULT and Kraken. 
  * GTDB is the most comprehensive library. 
    * Consult DB is [here](https://tera-trees.com/data/consult/v1.0.0/all_nbrhood_kmers_k32_p3l2clmn7_K15-map2-171_gtdb.tar.gz) 
    * Kraken-II DB is [here](https://drive.google.com/file/d/1PEIq70XKL8BSVc3WasL1mxCRmnHzUXPP/view?usp=sharing). 
  * All links to all of our reference libraries are available on our raw [data github for CONSULT](https://github.com/noraracht/lsh_raw_data). 


### Instruction for kraken:

We suggest using the default value for `alpha` option which is 0. This recommendation is based on our empirical findings from [a previous paper](https://onlinelibrary.wiley.com/doi/abs/10.1111/1755-0998.13135). 

To query kraken DB we use:

~~~bash
kraken2 --use-names --threads 24 --report REPORT_FILE_NAME --db DATABASE_NAME --confidence alpha --classified-out CLASSIFIED_FASTQ_FILE --unclassified-out UNCLASSIFIED_FASTQ_FILE QUERY_FASTQ_FILE > KRAKEN_OUTPUT_FILE
~~~


### Instruction for CONSULT
Instruction for CONSULT (you can go straight to query):

#### Installation

CONSULT is available under `/cluster/projects/nn9458k/oh_know/teachers/bin/consult_search`.
To install and compile search command on your machine:
~~~bash
git clone https://github.com/noraracht/CONSULT.git
cd CONSULT/
g++ main_search.cpp -std=c++11 -fopenmp -O3 -o main_search
~~~

#### Query
To query sequence reads against reference database we ran

~~~bash
./main_search -i DB_FOLDER_NAME -c 1 -t 24 -q QUERY_FOLDER_NAME
~~~

Here,  arguments are:

  * `-i` - name of the reference database
  * `-c` - the lowest number of k-mers that is required to mark sequencing read as classified. For instance, if at least one k-mer match is enough to classify a read, "c" should be set to 1. If at least two k-mer matches are required to call read a match, "c" should be set to 2.
  * `-t` - number of threads
  * `-q` - name of the folder where queries are located
