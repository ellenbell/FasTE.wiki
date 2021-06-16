# Part 1: TE Library Generation 

## TE Annotation with [EDTA](https://github.com/oushujun/EDTA)
```
conda activate EDTA 
perl [path to EDTA script]/EDTA.pl --genome [path to fasta file genome assembly] --species others --sensitive 1 --threads 42 
exit

 --genome [file]                  Path to genome FASTA file 
 --species [rice|Maize|others]    In this instance we were working on a teleost fish species so used "others" 
 --sensitive [0|1]                Use RepeatModeler to identify remaining TEs (1) or not (0, default), we ran it with RepeatModeler 
 --threads                        Number of threads to run this script (default 4), we ran it with 42 

Other settings are available, see https://github.com/oushujun/EDTA 
 ```

This was tested with Linux Ubuntu (v18.04.5), 32 cores, 64 threads, 128GB RAM on a genome (size c.700MB). <br />
On this system with this genome, EDTA ran in c.60 hours. <br />
 
## TE Classification with [DeepTE](https://github.com/LiLabAtVT/DeepTE)
```
conda activate py36
python [path to DeepTE]DeepTE.py -d [path to working directory] -o [path to output directory] -i [path to EDTA library FASTA] -sp M -m M
exit

-d               Pathway to a working directory where intermediate files for each step are stored
-o               Pathway to an output directory where output files are stored
-i               Input sequences that are unknown TE or DNA sequences, in this case your EDTA made TE library
-sp [P|M|F|O]    P: Plants, M: Metazoans, F: Fungi and O: Others. This was a teleost fish species so M was used
-m [P|M|F|P|U]   This argument directly downloads the desired model directory if -m_dir is used users will need to download the model directory themselves

Other settings are available, see https://github.com/LiLabAtVT/DeepTE
```

This was tested with Linux Ubuntu (v18.04.5), 32 cores, 64 threads, 128GB RAM on an EDTA made library (size 8.6MB).
On this system with this EDTA library, DeepTE ran in under 12 hours.  <br />

## Header Clean-Up

The headers in the output from DeepTE contain some attempted classifications from EDTA that are now surplus to requirement. <br />
For example:
```
Example headers from the raw EDTA library output:
>TE_00000000#Unknown
>TE_00000001#Unknown
>TE_00000002#Unknown
>TE_00000003#Unknown
>TE_00000004#Unknown

Example headers from the EDTA/DeepTE library output:
>TE_00000000#Unknown__ClassI_LTR_Gypsy
>TE_00000001#Unknown__ClassI_LTR_Copia
>TE_00000002#Unknown__ClassI_LTR_Gypsy
>TE_00000003#Unknown__ClassI_LTR_Gypsy
>TE_00000004#Unknown__ClassI_LTR_Gypsy
```
Headers can be simplified by running the following bash command to clean up the library headers. This makes downstream screening and analysis easier. <br />
```
bash
sed -e 's/\(#\).*\(__\)/\1\2/'  [path to DeepTE.fasta] > [path to cleaned up library]

Example headers in cleaned library:
>TE_00000000#__ClassI_LTR_Gypsy
>TE_00000001#__ClassI_LTR_Copia
>TE_00000002#__ClassI_LTR_Gypsy
>TE_00000003#__ClassI_LTR_Gypsy
>TE_00000004#__ClassI_LTR_Gypsy
```

