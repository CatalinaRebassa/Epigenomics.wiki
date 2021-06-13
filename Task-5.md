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





