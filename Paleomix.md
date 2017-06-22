# Quick start
<pre>
$ <b>export MODULEPATH=/data/acad/apps/modules/all:$MODULEPATH</b>
$ <b>module load paleomix-meta</b>
$ <b>bam_pipeline run --jar-root $JAR_ROOT makefile.yaml</b>
...
</pre>

<b>NOTE:</b> No other `module load` commands are required, as loading the `paleomix-meta` module will load all dependencies. <b>The instructions below are old</b> and may indicate the use of other modules, which may be disregarded. In addition, the old scripts may require modification to reflect migration of server modules circa April/May 2017. See [[Modules]].

Paleomix has [[extensive documentation|http://paleomix.readthedocs.io/en/latest/bam_pipeline/index.html]]. Please read it!

# NGS processing pipeline
###### SABRE for demultiplexing then paleomix for data processing – Julien Soubrier - 05.2016
###### Scripts are available at:
> https://bitbucket.org/acadbioinfo/acad_ngs_pipeline/src (CurrentVersion)

## Step1 - Demultiplexing
#### In /1_Demux
Excel spreadsheet in **Example_Data_Index1/BarcodeDemux_FileBuilder.xlsx** can be used to help build barcode files

* You can follow the example excel speadsheet provided for naming convention
* Do not use special characters or spaces in any field
* Do not use numbers as the first character of sample names (against Paleomix makefile rules) - ideally the name starts with ACAD number (e.g., A3133)

**Example_Data_Index1/MakeBarcodeFiles.py** can be used to generate all **barcde_R1_** files from **BcBuilder_R1.txt**

## Step2 - Paleomix
#### In /2_Paleomix
* 000_Run_bam_pipeline.sh
> Runs Paleomix using the makefile generated after demultiplexing

* 000_PaleoStats.sh
> Generates a table with useful stats

* 000_CallWMGConsensus.sh
> Calls SNPs and generate a consensus mito genome with pre-defined depth and quality thresholds bellow which bases are called 'N'

## Further steps
#### Complexity estimate with PreSeq

```
mkdir 5_Complexity
cd 5_Complexity

for i in ../3_Map_BWA_AdapterRemovalPE_sabre/*R1R2_Collapsed_QualMap30_Sort.bam; do \
COUNT=`samtools view -c $i`; \
STEP=`echo "scale=2; $COUNT/10" | bc`; \
preseq c_curve -v  -s $STEP -o $(basename "${i/_QualMap30_Sort\.bam/_complexity.txt}") -B $i 2> $(basename "${i/_QualMap30_Sort\.bam/_complexity_summary.txt}"); \
done
```


## Instructions to install Paleomix on a mac

http://paleomix.readthedocs.org/en/latest/

If pip is not installed on the machine yet (or needs updating)

https://pip.pypa.io/en/stable/installing/

Install Paleomix and Pysam

'sudo pip install paleomix'

#### Install software dependencies
Samtools/BCFtools/HTSlib

http://www.htslib.org/download/

Picard Tools


https://github.com/broadinstitute/picard/releases/tag/2.2.1

BWA

https://sourceforge.net/projects/bio-bwa/files/

MapDamage

http://ginolhac.github.io/mapDamage/mac_install.html

>No need for Pysam (already installed with Paleomix)

```
git clone https://github.com/ginolhac/mapDamage.git mapDamage
cd mapDamage
git submodule update --init
sudo python setup.py install
sudo pip install Cython
```

Java

>Need JDK (not JRE) for new java to be recognised through terminal

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
