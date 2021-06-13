# EN‐TEx ATAC‐seq data: downstream analyses

## 1. Move to folder ATAC-seq, and create folders to store bigBed data files and peaks analyses files.Make sure the files are organized in a consistent way as done for ChIP-seq.

First, we need Run the docker and clone epigenomics repository; 

```
sudo docker run -v $PWD:$PWD -w $PWD --rm -it dgarrimar/epigenomics_course

git clone https://github.com/bborsari/epigenomics_uvic

```

Let's create all the folders needed for the storage of the different files; 

```
cd epigenomics_uvic

cd ATAC-seq

mkdir data

cd data

mkdir bigBed.files

cd ..

mkdir analyses

cd data

mkdir bed.files

cd ..

mkdir annotation

cd analyses

mkdir peaks.analysis

cd ..
```

## 2. Retrieve from a newly generated metadata file ATAC-seq peaks (bigBed narrow, pseudoreplicated peaks, assembly GRCh38) for stomach and sigmoid_colon for the same donor used in the previous sections.

We need to download specific files from the ENCODE (ENTEX), we selected the donor ENCDO451RUA
Experiment with: 

    - Assay type: DNA binding
    - Status: released
    - Genome assembly: GRCh38
    - Biosample term name: stomach AND sigmoid colon
    
We have selected a total of 28 experiments: 12 for stomach and 16 for sigmoid colon. 

```
cp /home/me/Downloads/files.txt /home/me/epigenomics_uvic/ATAC-seq/files.txt

```

### Let's download the metadata file using the script download.metadata.sh

```
./bin/download.metadata.sh "https://www.encodeproject.org/metadata/?type=Experiment&replicates.library.biosample.donor.uuid=d370683e-81e7-473f-8475-7716d027849b&status=released&assay_slims=DNA+accessibility&biosample_ontology.term_name=sigmoid+colon&biosample_ontology.term_name=stomach&assembly=GRCh38&assay_title=ATAC-seq" 

head -1 metadata.tsv | awk 'BEGIN{FS=OFS="\t"}{for (i=1;i<=NF;i++){print $i, i}}'
```

### Now, we have to filter the information; 

```
grep -F "bigBed_narrow" metadata.tsv | grep -F "pseudoreplicated_peaks" | grep -F "GRCh38" | awk "BEGIN{FS=OFS="\t"}{print $1, $10, $22}" | sort -k2,2 -k1,1r | sort -k2,2 -u > analyses/bigBed.peaks.ids.txt
```

The ids obtained are;ENCFF28TUHP for sigmoid colon and ENCFF762IFP for stomach. 

### Now we can obtain the bigBed peak calling files
```
cut -f1 analyses/bigBed.peaks.ids.txt |\
while read filename; do
  wget -P data/bigBed.files "https://www.encodeproject.org/files/$filename/@@download/$filename.bigBed"
done
```
### Check the integrity of the downloaded files:

```
  ../bin/selectRows.sh <(cut -f1 analyses/"$file_type".*.ids.txt) metadata.tsv | cut -f1,45 > data/"$file_type".files/md5sum.txt

  # compute MD5 hash on the downloaded files 
  cat data/"$file_type".files/md5sum.txt |\
  while read filename original_md5sum; do 
    md5sum data/"$file_type".files/"$filename"."$file_type" |\
    awk -v filename="$filename" -v original_md5sum="$original_md5sum" 'BEGIN{FS=" "; OFS="\t"}{print filename, original_md5sum, $1}' 
  done > tmp 
  mv tmp data/"$file_type".files/md5sum.txt

  # make sure there are no files for which original and computed MD5 hashes differ
  awk '$2!=$3' data/"$file_type".files/md5sum.txt

done
```
### Convert bigBed files to BED files
To do this we use the `bigBedToBed` command:

```
cut -f1 analyses/bigBed.peaks.ids.txt |\
while read filename; do
  bigBedToBed data/bigBed.files/"$filename".bigBed data/bed.files/"$filename".bed
done

```

## 3. For each tissue, run an intersection analysis using BEDTools:
### REPORT 1)Number of peaks that intersect promoter regions

First we need is download the list of promoters ([-2 kb, +2 Kb] from TSS) of protein-coding genes. We store in `annotation` folder.

```
cp /home/me/Downloads/gencode.v24.protein.coding.non.redundant.TSS.bed /home/me/epigenomics_uvic/ATAC-seq/annotation/gencode.v24.protein.coding.non.redundant.TSS.bed

```
Retrieve genes with peaks at the promoter region in each tissue:

```
cat analyses/bigBed.peaks.ids.txt |\
while read filename tissue; do bedtools intersect -a data/bed.files/"$filename".bed -b annotation/gencode.v24.protein.coding.non.redundant.TSS.bed -u |\
cut -f7 | sort -u > analyses/peaks.analysis/genes.with.peaks."$tissue".txt done

```

#### Number of peaks that intersect promoter regions
*For Simoid Colon:*

```
wc -l analyses/peaks.analysis/genes.with.peaks.sigmoid_colon.txt ## Result: 38071 peaks
```
*For Stomach:*

```
wc -l analyses/peaks.analysis/genes.with.peaks.stomach.txt ## Result: 33169 peaks
```

### REPORT 2)The number of peaks that fall outside gene coordinates (whole gene body, not just the promoter regions).

First we need to copy the file `gencode.v24.protein.coding.gene.body.bed`(used for ChIP-seq):

```
cp /home/me/epigenomics_uvic/ChIP-seq/annotation/gencode.v24.protein.coding.gene.body.bed /home/me/epigenomics_uvic/ATAC-seq/annotation/gencode.v24.protein.coding.gene.body.bed
```
Retrieve genes with peaks  in each outside gene coordinates in each tissue:

```
cat analyses/bigBed.peaks.ids.txt |\
while read filename tissue; do bedtools intersect -a data/bed.files/"$filename".bed -b annotation/gencode.v24.protein.coding.gene.body.bed -v |\
sort > analyses/peaks.analysis/genes.with.peaks."$tissue".outside.txt
```
*For Simoid Colon:*
```
wc -l analyses/peaks.analysis/genes.with.peaks.sigmoid_colon.outside.txt ## Result: 37035 peaks
```
*For Stomach:*
```
wc -l analyses/peaks.analysis/genes.with.peaks.stomach.outside.txt ## Result: 34537 peaks
```
