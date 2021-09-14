

# 1. Using MISA for mixed genome skim analyses 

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
~~~