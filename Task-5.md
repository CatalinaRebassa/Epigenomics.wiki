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
