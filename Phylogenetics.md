> Considering an alignment file in phylip format *"FileName.phy"*, where **Y=FileName**

> Or in a script:

```
Y=${1/\.*/}
```

******
# Substitution model and Partitioning
## ModelGenerator
http://mcinerneylab.com/software/modelgenerator/

```
java -jar ./modelgenerator.jar ${Y}.phy 6
```

> Where 6 is the number of Gamma categories

## PartitionFinder
`http://www.robertlanfear.com/partitionfinder/`

******
******

# PhyML
> Rapid Maximum Likelihood phylogenetic method

> Good for medium to large alignments (e.g., 150 WMG)

`https://github.com/stephaneguindon/phyml`

## Command line examples
```
# -d	nucleotide
# -m	specified model of evolution (e.g. HKY85, TN93, GTR...)
# -t	Ti/Tv estimated
# -v	estimated proportion of invariant sites
# -c	6 rate categories
# -a	estimated gamma shape parameter

# --print site lnl
# --free rates

> Without bootstrap
phyml --input ${Y}.phy --datatype nt --model HKY85 -f m --ts/tv e --pinv 0 --nclasses 6 --alpha e --search BEST

> Without aLRT statistics (bootstrap approximate)
phyml --input ${Y}.phy --datatype nt --model HKY85 --bootstrap -1 -f m --ts/tv e --pinv 0 --nclasses 6 --alpha e --search BEST
```

******
******

# RAxML
> Very rapid Maximum Likelihood phylogenetic method

> Good for large and very large alignments (full exomes, or hundreds of taxa)

`http://sco.h-its.org/exelixis/web/software/raxml/index.html`

`http://sco.h-its.org/exelixis/web/software/raxml/hands_on.html`

## Command line examples
### For DNA alignment

#### Without bootstrap
```
raxmlHPC-PTHREADS-SSE3 -T 4 -p 12345 -m GTRGAMMA -s ${Y}.phy -n ${Y}
```

> -T4           Runs on 4 cores

> -m GTRGAMMA   Runs using GTR substitution model and Gamma model of rate heterogeneity

#### With 500 rapid bootstrap
```
raxmlHPC-PTHREADS-SSE3 -T 4 -f a -p 12345 -x 12345 -N 500 -m GTRGAMMA -s ${Y}.phy -n ${Y}
```


### For multiState data (e.g., SNPs or morphological data)
> Default model is GTR, see tutorial for further option (-K ORDERED|MK|GTR)

```
raxmlHPC-PTHREADS-SSE3 -T 4 -p 12345 -m MULTIGAMMA -s ${Y}.phy -n ${Y}
raxmlHPC-PTHREADS-SSE3 -T 4 -f a -p 12345 -x 12345 -N 500 -m MULTIGAMMA -s ${Y}.phy -n ${Y}
```

******
******

# BEAST
v 1.x Developer tutorials: `http://beast.bio.ed.ac.uk/tutorials`

v 2.x Develper tutorials: `http://beast2.org/tutorials/`
