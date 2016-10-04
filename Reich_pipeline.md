## Reich Pipeline      

Pipeline:

         1. SortSplitBam

         2. TrimReadGroup

         3. BwaAln             # bwa aln

         4. BwaSampe           # bwa sampe

         5. SplitByChromosome  # merge split files and (re)split by chromosome

         6. RmDup_BuildIndex   # samtools rmdup + index

         7. RealignTarget      # gatk indel realign target creator

         8. IndelRealigner     # gatk indel realigner

         9. UnifiedGenotyper   # gatk unifiedGenotyper

```
InBAM=$1
projectDir=$2
tmpDir=$3
tmpOut=$tmpDir/$(basename $InBAM)/Out
toolsDir=$projectDir/tools
refDir=$projectDir/reference
nSPLIT=48
```

### 1. SortBam

>  $SAMTOOLS sort -n $IN $OUT

>  # Options:

>     -n: Sort by read names rather than by chromosomal coordinates.

>     -o: Output the final alignment to the standard output.

>     -m INT: Approximately the maximum required memory per thread. [500000000]

>     -l: compression level - works?

sort -> convert to sam -> cut tags -> convert to bam

##### 1.1. Build index
 ```
 samtools index $InBAM
 ```

##### 1.2. Calculate number of reads
```
 nREADS=$( samtools idxstats $InBAM | cut -f 3,4 | sed 's/\t/+/;s/^/.+/' | bc | tail -1 )
 echo nREADS
```
 > -@ > 16 is not recommend as samtools will make >2 temporary disk files per thread.
   Also, '-l 0' option is not recommended unless disk space > 5x input file.
   Last, '-S -1' (fast compression) can be used instead of '-Su' (uncompressed)  

 ```
 tmpOut=$tmpDir/out/$(basename $InBAM)".bam"
 REF=$/GRCh37.fa # Reference file

 samtools sort -o -n -@ 16 -m 12G -l 0 $InBAM | \
 samtools view - | cut -f1-11            | \
 samtools view -Su -T $REF - > $tmpOut
 ```

### 2. TrimReadGroup
Strip out the mapping information and tags (removeTagMapping) + trim and merge reads (mergeTrimReadsBam)

```
$REMOVE_TAG_MAPPING $IN  /dev/stdout |
$ADD_RG_CTEAM /dev/stdin /dev/stdout $RG_ID |
$MERGE_TRIM_READS_BAM --keepOrig -o $OUT --log $OUT.trim.log /dev/stdin
```

### 3. BwaAln

> Usage:   bwa aln [options] <prefix> <in.fq>
 # Options:
         -t INT    number of threads [1]
         -q INT    quality threshold for read trimming down to 35bp [0]
         -b        the input read file is in the BAM format
```
    ($BWA aln -q 15 -t 2 $REF1 -b1 $IN > $OUT.sai1 ) >& $OUT.sai1.oe
    ($BWA aln -q 15 -t 2 $REF1 -b2 $IN > $OUT.sai2 ) >& $OUT.sai2.oe
```

### 4. BwaSampe

> Usage: bwa sampe [options] <prefix> <in1.sai> <in2.sai> <in1.fq> <in2.fq>
    # Options:
      -r STR   read group header line such as '@RG\tID:foo\tSM:bar' [null]
      -P       preload index into memory (for base-space reads only)
      -o INT   maximum occurrences for one end [100000]
    # Notes: 1. For SOLiD reads, <in1.fq> corresponds R3 reads and <in2.fq> to F3.
>             2. For reads shorter than 30bp, applying a smaller -o is recommended to
               to get a sensible speed at the cost of pairing accuracy.

```
$BWA sampe  $REF $OUT.sai1 $OUT.sai2 $IN $IN | $SAMTOOLS view -Su - | $SAMTOOLS sort -o -@ 2 -m 3G - $OUT.sort) >& $OUT.sais2aln.oe
```

### 5. SplitByChromosome
As Samtool rmdup can handle one file only and it does rmdup per chromosome, merge split bam files here and (re)split by chromosome, using gatk printreads.

```
for chr in $(seq 1 22) X Y MT;
        do
           tmpOut=$tmpDir/out/$id.$chr.bam;
           {s[java]} -Djava.io.tmpdir=$tmpDir -Xmx8G \
           -jar {s[gatk]} -R {s[ref2]} -T PrintReads -et NO_ET -K {s[no_et_key]} \
           -L "$chr"                    \
           -o "$tmpOut"                 \
           -nct 2                       \
           -I $tmpDir/input.list > $tmpDir/gatk.$chr.out &
           echo "$!" >> $tmpDir/pids;
        done
for job in $(cat $tmpDir/pids); do wait $job; done
```

### 6. RmDup_BuildIndex

```
IN=$DIR/mapped_hg19_v3/$ID/$ID.sort.bam
OUT=$DIR/mapped_hg19_v3/$ID/$ID.dedup.bam
$SAMTOOLS rmdup $IN $OUT
$SAMTOOLS index     $OUT
```

### 7. RealignTarget
```
IN=$DIR/mapped_hg19_v3/$ID/$ID.dedup.bam
OUTDIR=$DIR/realign/$ID && mkdir -p $OUTDIR

java -Xmx4g \
  -jar $GATK \
  -T RealignerTargetCreator \
  -R $REF2 \
  -L $chr \
  -I $IN \
  -o $OUTDIR/$chr.intervals  
```

### 8. IndelRealigner
gatk indel realigner
```
IN=$DIR/mapped_hg19_v3/$ID/$ID.dedup.bam
OUTDIR=$DIR/realign/$ID && mkdir -p $OUTDIR
OUT=$OUTDIR/$chr.realign.bam

java -Xmx4g \
    -jar $GATK \
    -T IndelRealigner \
    -R $REF2 \
    -L $chr \
    -I $IN \
    -targetIntervals $OUTDIR/$chr.intervals \
    -o $OUT
```
### 9. UnifiedGenotyper
gatk unifiedGenotyper
```
IN=$DIR/realign/$ID/$chr.realign.bam
OUT=$DIR/realign/$ID/$chr.realign.vcf

java -Xmx4g \
  -jar $GATK \
  -T UnifiedGenotyper \
  -R $REF2 \
  -L $chr \
  -I $IN \
  -D $DBSNP \
  -o $OUT \
  -dcov 600 \
  -glm SNP \
  -out_mode EMIT_ALL_SITES \
  -stand_call_conf 5.0 \
  -stand_emit_conf 5.0\
  -inputPrior 0.0010 \
  -inputPrior 0.4995 \
  -A GCContent \
  -A BaseCounts
```

### 10. VariantFiltration (optional)
```
IN=$DIR/realign/$ID/$chr.realign.vcf
OUT=$DIR/realign/$ID/$chr.realign.filt.vcf

(java -Xmx8g \
      -jar $GATK \
      -T VariantFiltration \
      -R $REF2 \
      -L $chr \
      -V $IN \
      -mask:BED $MASK \
      -o $OUT
      -filter \"QUAL\<20.0\" -filter \"QD\<2.0\" -filter \"MQ\<20.0\" \
      -filter \"DP\<5\" \
      -filter \"DP\>50\"
      -filterName LowQual \
      -filterName LowQD \
      -filterName LowMQ \
      -filterName LowDP \
      -filterName HighDP \
      -maskName NotInMask) >& $ID.realign.$chr.filt.vcf.oe
```

***
## Reich Pipeline projectDir Setup

The pipeline requires a projectDir:

```
projectDir/
├── tools/
│   ├── addRG_CTEAM
│   ├── bwa.v0.5.10
│   ├── gatk.v2.5-2.jar
│   ├── java -> /groups/cbi/WGA/tools/jre1.7.0_21/bin/java
│   ├── mergeTrimReadsBAM
│   ├── removeTagsMapping
│   └── samtools.v0.1.18_r580
└── reference/
    ├── dbsnp_137.b37.vcf
    ├── dbsnp_137.b37.vcf.idx
    ├── hs37d5.dict
    ├── hs37d5.fa
    ├── hs37d5.fa.fai
    ├── hs37d5.fa.gz
    ├── hs37d5.fa.gz.amb
    ├── hs37d5.fa.gz.ann
    ├── hs37d5.fa.gz.bwt
    ├── hs37d5.fa.gz.fai
    ├── hs37d5.fa.gz.pac
    ├── hs37d5.fa.gz.rbwt
    ├── hs37d5.fa.gz.rpac
    ├── hs37d5.fa.gz.rsa
    ├── hs37d5.fa.gz.sa
    └── hs37m_mask35_50.flt.bed.gz
```
