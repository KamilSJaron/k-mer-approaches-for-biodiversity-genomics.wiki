

# Using MISA for mixed genome skim analyses 

We will now place a mixed individual (a known hybrid called *Saccharomyces pastorianus*) onto the tree using a double-placement tool called MISA. 

~~~bash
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
~~~

You will see the following beautiful result. 

![](https://github.com/smirarab/tutorials/raw/master/pastorianus.png)
* Top: the full reference tree before removing Saccharomyces cerevisiae. The Two blue branches are known constituents of *Saccharomyces pastorianus*. 
* Bottom: Results of placement of *Saccharomyces pastorianus* on the tree after removing Saccharomyces cerevisiae. 
