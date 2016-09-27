# NGS processing pipeline
###### SABRE for demultiplexing then paleomix for data processing
###### Julien Soubrier - 05.2016

### Step1 - Demultiplexing
#### In /1_Demux
##### Excel spreadsheet in **Example_Data_Index1/BarcodeDemux_FileBuilder.xlsx** can be used to help build barcode files
* You can follow the example excel speadsheet provided for naming convention*
* Do not use special characters or spaces in any field*
* Do not use numbers as the first character of sample names (against Paleomix makefile rules) - ideally the name starts with ACAD number (e.g., A3133)*

##### **Example_Data_Index1/MakeBarcodeFiles.py** can be used to generate all **barcde_R1_** files from **BcBuilder_R1.txt**

### Step2 - Paleomix
#### In /2_Paleomix



### Instructions to install Paleomix on a mac

http://paleomix.readthedocs.org/en/latest/

#### If pip is not installed on the machine yet (or needs updating)
https://pip.pypa.io/en/stable/installing/

#### Install Paleomix and Pysam
sudo pip install paleomix

#### Install other soft
##### Samtools/BCFtools/HTSlib
http://www.htslib.org/download/

#### Picard Tools
https://github.com/broadinstitute/picard/releases/tag/2.2.1

#### BWA
https://sourceforge.net/projects/bio-bwa/files/

#### MapDamage
http://ginolhac.github.io/mapDamage/mac_install.html
No need for Pysam (already installed with Paleomix)

git clone https://github.com/ginolhac/mapDamage.git mapDamage
cd mapDamage
git submodule update --init
sudo python setup.py install
sudo pip install Cython

#### Java
Need JDK (not JRE) for new java to be recognised through terminal
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
