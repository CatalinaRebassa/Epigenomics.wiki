# Distal regulatory activity
## Study distal regulatory activity
In **Task 4** we obtain a set of ATAC-seq peaks in stomach and sigmoid_colon that lie outside gene coordinates.
We will use these peaks as a starting point to build a catalogue of distal regulatory regions.

## Task 1: Create a folder `regulatory_elements` inside `epigenomics_uvic`. This will be the folder where you store all your subsequent results.

First, we need Run the docker; 

```
sudo docker run -v $PWD:$PWD -w $PWD --rm -it dgarrimar/epigenomics_course
```

Let's create all the folders needed for the storage of the different files;
```
cd epigenomics_uvic

mkdir regulatory_elements
mkdir annotation
mkdir data
mkdir data/bed.files
mkdir data/bigBed.files
mkdir analyses
mkdir analyses/peaks.analyses
```

## Task 2: Distal regulatory regions are usually found to be flanked by both H3K27ac and H3K4me1. From your starting catalogue of open regions in each tissue, select those that overlap peaks of H3K27ac AND H3K4me1 in the corresponding tissue. You will get a list of candidate distal regulatory elements for each tissue. How many are they?

### Download the peaks for H3K4me1 and then obtain its bidBed conversion:

```
grep -F H3K4me1 ../ChIP-seq/metadata.tsv | grep -F "bigBed_narrowPeak" |\
grep -F "pseudoreplicated_peaks" | grep -F "GRCh38" |\
awk 'BEGIN{FS=OFS="\t"}{print $1,$10,$22}' | sort -k2,2 -k1,1r |\
sort -k2,2 -u > analyses/bigBed.peaks.H3K4me1.txt

cut -f1 analyses/bigBed.peaks.H3K4me1.txt |\
while read filename; do wget -P data/bigBed.files "https://www.encodeproject.org/files/$filename/@@download/$filename.bigBed" done
```
### Download the peaks for H3K27ac and then obtain its bidBed conversion:

```
grep -F H3K27ac ../ChIP-seq/metadata.tsv | grep -F "bigBed_narrowPeak" |\
grep -F "pseudoreplicated_peaks" | grep -F "GRCh38" |\
awk 'BEGIN{FS=OFS="\t"}{print $1,$10,$22}' | sort -k2,2 -k1,1r |\
sort -k2,2 -u > analyses/bigBed.peaks.H3K27ac.txt

cut -f1 analyses/bigBed.peaks.H3K27ac.txt |\
while read filename; do wget -P data/bigBed.files "https://www.encodeproject.org/files/$filename/@@download/$filename.bigBed" done
```
### Check the integrity of the downloaded files.

#### For H3K4me1:

```
for file_type in bigBed; do ../bin/selectRows.sh <(cut -f1 analyses/"$file_type".*.peaks.H3K4me1.txt) metadata.tsv |\
cut -f1,45 > data/"$file_type".files/md5sum.H3K4me1.txt |\ 
cat data/"$file_type".files/md5sum.H3K4me1.txt |\
while read filename original_md5sum; do md5sum data/"$file_type".files/"$filename"."$file_type" |\
awk -v filename="$filename" -v original_md5sum="$original_md5sum" 'BEGIN{FS=" "; OFS="\t"}{print filename, original_md5sum, $1}' done > tmp mv tmp data/"$file_type".files/md5sum.H3K4me1.txt awk '$2!=$3' data/"$file_type".files/md5sum.H3K4me1.txt done

head data/bigBed.files/md5sum.H3K4me1.txt
```
#### For H3K27ac: 

```
for file_type in bigBed; do ../bin/selectRows.sh <(cut -f1 analyses/"$file_type".*.peaks.H3K27ac.txt) metadata.tsv |\
cut -f1,45 > data/"$file_type".files/md5sum.H3K27ac.txt |\ 
cat data/"$file_type".files/md5sum.H3K27ac.txt |\
while read filename original_md5sum; do md5sum data/"$file_type".files/"$filename"."$file_type" |\
awk -v filename="$filename" -v original_md5sum="$original_md5sum" 'BEGIN{FS=" "; OFS="\t"}{print filename, original_md5sum, $1}' done > tmp mv tmp data/"$file_type".files/md5sum.H3K27ac.txt awk '$2!=$3' data/"$file_type".files/md5sum.H3K27ac.txt done

head data/bigBed.files/md5sum.H3K27ac.txt
```
### Convert bigBed files to bed files.
To do this we use the `bigBedToBed` command:

#### For H3K4me1:

```
cut -f1 analyses/bigBed.peaks.H3K4me1.txt |\
while read filename; do bigBedToBed data/bigBed.files/"$filename".bigBed data/bed.files/"$filename".H3K4me1.bed done
```
#### For H3K27ac:

```
cut -f1 analyses/bigBed.peaks.H3K27ac.txt |\
while read filename; do bigBedToBed data/bigBed.files/"$filename".bigBed data/bed.files/"$filename".H3K27ac.bed done
```
### Run an intersection analysis using BEDTools:

#### For Simoid Colon:
```
bedtools intersect -a ../ATAC-seq/analyses/peaks.analysis/genes.with.peaks.sigmoid_colon.outside.txt -b data/bed.files/ENCFF724ZOF.bed data/bed.files/ENCFF872UHN.bed -u |\
sort -u > analyses/peaks.analyses/genes.peaks.overlap.sigmoid_colon.txt
```
```
wc -l analyses/peaks.analyses/genes.peaks.overlap.sigmoid_colon.txt ## Result: 23130 peaks
```

#### For Stomach:

```
bedtools intersect -a ../ATAC-seq/analyses/peaks.analysis/genes.with.peaks.stomach.outside.txt -b data/bed.files/ENCFF844XRN.bed data/bed.files/ENCFF977LBD.bed -u |\
sort -u > analyses/peaks.analyses/genes.peaks.overlap.stomach.txt
```
```
wc -l analyses/peaks.analyses/genes.peaks.overlap.stomach.txt ## Result: 18028 peaks
```

## Task 3: Focus on regulatory elements that are located on chromosome 1 and generate a file regulatory.elements.starts.tsv that contains the name of the regulatory region (i.e. the name of the original ATAC-seq peak) and the start (5') coordinate of the region.

#### For Simoid Colon:
```
grep -F “chr1” analyses/peaks.analyses/genes.peaks.overlap.sigmoid_colon.txt |\
awk 'BEGIN{FS=OFS="\t"} {print $4,$2}’ > analyses/peaks.analyses/regulatory.elements.starts.sigmoid_colon.tsv

wc -l regulatory.elements.starts.sigmoid_colon.tsv ## Result: 10734 peaks
```

#### For Stomach:
```
grep -F “chr1” analyses/peaks.analyses/genes.peaks.overlap.stomach.txt |\
awk 'BEGIN{FS=OFS="\t"} {print $4,$2}’ > analyses/ peaks.analyses/regulatory.elements.starts.stomach.tsv

wc -l regulatory.elements.starts.stomach.tsv ## Result: 8602 peaks
```

## Task 4: Focus on protein-coding genes located on chromosome 1. From the BED file of gene body coordinates that you generated here, prepare a tab-separated file called gene.starts.tsv which will store the name of the gene in the first column, and the start coordinate of the gene on the second column (REMEMBER: for genes located on the minus strand, the start coordinate will be at the 3'). Use the command below as a starting point:

```
awk 'BEGIN{FS=OFS="\t"} $1==”chr1” {if ($6=="+"){start=$2} else {start=$3}; print $4, start}' ../ChIP-seq/annotation/gencode.v24.protein.coding.gene.body.bed > analyses/gene.starts.tsv

wc -l analyses/gene.starts.tsv ## Result: 2047
```

## Task 5: Download or copy this python script inside the epigenomics_uvic/bin folder:

```
mv get.distance.py /home/me/epigenomics_uvic/bin/
cd /home/me/epigenomics_uvic/bin/
```
### Have a look at the help page of this script to understand how it works.

```
python ../bin/get.distance.py -h
```

This script takes as input two distinct arguments: 1) `--input `corresponds to the file `gene.starts.tsv` (i.e. the file you generated in Task #4); 2) `--start `corresponds to the 5' coordinate of a regulatory element. Complete the python script so that for a given coordinate `--start` the script returns the closest gene, the start of the gene and the distance of the regulatory element.

To make sure your script is working fine, run the following command:
```
python ../bin/get.distance.py --input gene.starts.tsv --start 980000
```
You should be getting this result:

`ENSG00000187642.9	982093 2093`


## Task 6. For each regulatory element contained in the file regulatory.elements.starts.tsv, retrieve the closest gene and the distance to the closest gene using the python script you created above. Use the command below as a starting point:

```
for tissue in stomach sigmoid_colon; do cat analyses/peaks.analyses/regulatory.elements.starts.$tissue.tsv |\
while read element start; do python ../bin/get.distance.py --input analyses/gene.starts.tsv --start $start done > analyses/peaks.analyses/regulatoryElements.genes.distances.$tissue.tsv done
```

With this comamand we obtain two files : `regulatoryElements.genes.distances.stomach.tsv` and `regulatoryElements.genes.distances.sigmoid_colon.tsv`

## Task 7: Use R to compute the mean and the median of the distances stored in regulatoryElements.genes.distances.tsv.

### Open R:
```
R
```
### Load data in R environment:

```
sigmoid_colon.Distances <- read.table("analyses/peaks.analyses/regulatoryElements.genes.distances.sigmoid_colon.tsv", sep="\t")

stomach.Distances <- read.table(""analyses/peaks.analyses/regulatoryElements.genes.distances.stomach.tsv", sep="\t")
```

### Compute the mean and the median for each tissue: 

#### For Simoid Colon:
```
mean <- mean(sigmoid_colon.Distances[,2])
mean ## Result: 155141.2

median <- median(sigmoid_colon.Distances[,2])
median ## Result: 51573
```

#### For Stomach:
```
mean <- mean(stomach.Distances[,2])
mean ## Result: 142698.2

median <- median(stomach.Distances[,2])
median ## Result: 47592
```



