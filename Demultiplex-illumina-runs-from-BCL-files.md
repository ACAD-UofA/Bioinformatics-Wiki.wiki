# Demultiplex illumina runs from BCL files based on adapter indexes
## 0. Loading BCL2FASTQ
The package is already available as a module on Phoenix:

	module load bcl2fastq2

## 1. Download the Run archive
Download the run archive, each lane to it’s own folder:

	mkdir laneX
	tar xvfz <laneX>.tar.gz -C laneX

## 2. Make a sample sheet
The sample sheet contains information about the study, the index sequences. It should have a format like this:

### 2.1. single index case:

	cat SampleSheet_singleIndex.csv
	[Header],,,,
	IEMFileVersion,4,,,
	Investigator Name,Your Name,,,
	Experiment Name,StudyName,,,
	Date,17/06/2018,,,
	Workflow,GenerateFASTQ,,,
	,,,,
	[Reads],,,,
	151,,,,
	151,,,,
	
	[Settings]
	CreateFastqForIndexReads,1,,,
	,,,,
	[Data],,,,
	Sample_ID,Sample_Name,I7_Index_ID,index
	sample1,study,GAII_Indexing_1,TCGCAGG
	sample2,study,GAII_Indexing_2,ATCGTGC

### 2.2. double index case:

	cat SampleSheet_doubleIndex.csv
	[Header],,,,,
	IEMFileVersion,4,,,,
	Investigator Name,Your Name,,,
	Experiment Name,StudyName,,,,
	Date,17/06/2018,,,,
	Workflow,GenerateFASTQ,,,,
	,,,,,
	[Reads],,,,,
	151,,,,,
	151,,,,,
	
	[Settings]
	CreateFastqForIndexReads,1,,,,
	,,,,,
	[Data],,,,,
	Sample_ID,Sample_Name,I7_Index_ID,index,I5_INdex_ID,index2
	A10001,Sample_A,D701,AATACTCG,D501,TATAGCCT
	A10002,Sample_B,D702,TCCGGAGA,D501,TATAGCCT
	A10003,Sample_C,D703,CGCTCATT,D501,TATAGCCT
	A10004,Sample_D,D704,GAGATTCC,D501,TATAGCCT

Additional information and options could be turned on/off as per: [illumina's sample sheet specs](https://www.illumina.com/content/dam/illumina-marketing/documents/products/technotes/sequencing-sheet-format-specifications-technical-note-970-2017-004.pdf).

## 3. Run demultiplexing on each lane
	module purge
	module load bcl2fastq/2.19.1.403 #for acad2/acad3 machines
	module load bcl2fastq2/2.19.1 #for phoenix

	mkdir -pv Demux_laneX # create a folder where the demultiplexed files will be written
	
	bcl2fastq -R ./laneX --sample-sheet=SampleSheet.csv --ignore-missing-positions --ignore-missing-controls --ignore-missing-filter --ignore-missing-bcls --output-dir=Demux_laneX/

## 4. OPTIONAL: Demultiplex using the internal barcodes
In this case you must create a file in a tab delimited format with the name of the sample, the reverse complement sequence of the P7 (right) barcode, the reverse complement sequence of the P5 (left) barcode:
```
sample_1	ATGCGGA	TGAATCT
sample_2	ATGGATT	ATAGTGA
sample_7	CAAAACT	TCGCTGC
```
And then run AdapterRemoval as follows:
```
module purge
module load AdapterRemoval/2.3.1-foss-2016b #for acad2/acad3 machines
module load AdapterRemoval/2.2.1-foss-2016b #for phoenix
```

	
	AdapterRemoval \
	--barcode-list ../barcodes1_HABtrial_allexcept_com.txt \
	--adapter1 AGATCGGAAGAGCACACGTCTGAACTCCAGTCACNNNNNNATCTCGTATGCCGTCTTCTGCTTG \
	--adapter2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT \
	--file1 ../SedimentPool1_R1.fastq.gz \
	--file2 ../SedimentPool1_R2.fastq.gz \
	--basename "HABTrial_demux_2" \
	--barcode-mm-r1 1 \
	--barcode-mm-r2 1 \
	--threads 20 \
	--demultiplex-only \
	--gzip

## 5. QC and filtering
We use fastp to merge (a.k.a collapse) overlapping paired reads, QC the data, and filter low quality sequences and residual adaptor/barcode sequences:

```
fastp --verbose \
	 --merge --overlap_len_require 10 \
	 --detect_adapter_for_pe  \
	 --trim_poly_x \
	 --length_required 25 \
	 --low_complexity_filter --complexity_threshold 55 \
	 --correction \
	 --overrepresentation_analysis \
	 --cut_front --cut_front_mean_quality 20 --cut_tail --cut_tail_mean_quality 20 \
	 --json file_fastp.json \
	 --html file_fastp.html \
	 --report_title file  \
	 --thread 8 \
	 --merged_out file_fastp_collapsed_filtered.fq.gz \
	 --out1 file_fastp_filtered_pair1.fq.gz \
	 --out2 file_fastp_filtered_pair2.fq.gz \
	 --in1 file.pair1.fastq.gz \
	 --in2 file.pair2.fastq.gz
```