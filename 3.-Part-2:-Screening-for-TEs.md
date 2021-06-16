# TE Screening with [RepeatMasker](https://www.repeatmasker.org)
Now that a *de novo* TE library has been produced it can be used in conjunction with RepeatMasker to screen for TEs. 

```
[pathway to RepeatMasker]RepeatMasker [pathway to the FASTA genome/transcriptome to be screened] -pa 48 -s -a -lib [pathway to the final EDTA/DeepTE FASTA library] -dir .

-pa           Gives the number of processess to use in parallel, in this case 48
-s [s|q|qq]   RepeatMasker is able to operate at different sensitivities/speeds with -q providing a quick, less sensitive screening and -s providing a slow and more sensivite screening, we used this more sensitive screening option
-a            Is an output option that shows alignments in a .align output file
-lib          Specifies that there is a de novo repeat library you wish to use 

Other settings are available, see https://www.repeatmasker.org
```

# RepeatMasker Output Clean-Up

RepeatMasker uses asterisks in its .out file to label repeats that overlap with one or more other hits that have a higher score. To create a list of distinct repeat hits the following bash command can be used to remove lines with an asterisk in them.  <br />
```
bash
awk '!/\*/' [repeatmasker.out] > [noasterisk_repeatmasker.out]
```
When using *de novo* libraries RepeatMasker sometimes also adds a superfluous -int notation to the TE name which can interfere with downstream parsing, these can be removed with the following bash command. <br />
```
bash
sed 's/-int//' [noasterisk_repeatmasker.out] > [tidy_noasterisk_repeatmasker.out]
```
# Parsing RepeatMasker Output with [RM_TRIPS](https://github.com/clbutler/RM_TRIPS)

Cleaned RepeatMasker output files will need to be further parsed prior to any downstream analysis of TE content. We recommend the use of [RM_TRIPS](https://github.com/clbutler/RM_TRIPS) which is an R based parse script that will; (i) remove repetitive elements not classed as TEs, (ii) merge closely positioned TE fragments of matching identity, (iii) remove duplicated isoforms (from transcriptomic data) and, (iv) remove fragments less then 80 base pairs long. It then outputs a .csv file which can be input for downstream applications. <br />

To run RM_TRIPS first download and open the RM_TRIPS scripts (ideally in R studio). <br />

Lines 10 to 13 of the R script should then be modified, as shown: <br />
```
### set up inputs
i <- '[Directory for output files]' #directory where .out file is located
j <- '[tidy_noasterisk_repeatmasker.out]' #set name of file
k <- '[Directory of the final cleaned TE library]' #directory where the repeatmasker library is found (.lib/fasta file)
l <- '[cleaned_denovo_TE_lib.fasta]'  #set name of .lib file

```
The RM_TRIPS script may now be run through sequentially and a .csv file of parsed RepeatMasker outputs will be produced in the specified output directory. <br />
