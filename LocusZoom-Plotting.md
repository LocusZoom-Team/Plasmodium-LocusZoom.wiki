### Information Regarding a Test Run using our Example for LocusZoom Plasmodium Falciparum Using Our Example Data

LocusZoom requires 3 files:

`example.assoc.log`: A logistic association file generated from your GWAS association test, via PLINK. We have provided 10 different files in the `AssociationFiles` folder.

`Example.genes`: A genelist generated from an annotated genome file. More information regarding *P. falciparum* annotated genome can be found at: https://www.malariagen.net/resource/34/

`LD.ld`: A linkage disequillibrium measurement file generated from bed files. To generate one with a SNP of interest, see the wiki's LD generation page.

In the `Example` folder, these files are pre-generated for you to try our LocusZoom run script, listed below.

### LD Script

NOTE: File paths differ based on your named directories and if you are using our LD files.

Chromosome: 7

SNP: 403621

Phenotype: Chloroquine resistance in monoclonal infections.

Code (You do not have to do this when running our wrapper script with the provided files in our `Example` folder):

```{bash}
./plink --bfile /home/user/Plasmodium-LocusZoom/LD_Bed/bed_file --allow-extra-chr --chr Pf3D7_07_v3 --from-bp 300000 --to-bp 500000 --r2 --ld-window 100000000 --ld-window-kb 500 --ld-window-r2 0 --ld-snp Pf3D7_07_v3:403621 --keep-allele-order --out /home/user/LD
```
### LocusZoom Run

`Rscript` `Rfile(runslocuszoom)` `associationfile` `ldfile` `leadSNP` `genefile` `secondarySNP` `bpoffset` `plottitle` `output`

```{bash}
Rscript test.R example.assoc.log LD.ld Pf3D7_07_v3:403621 Example.genes Pf3D7_07_v3:385921 10000 SNP_403621_Association_With_Mono /home/user/Plasmodium-LocusZoom/Example/output.jpeg
```

### Example Run: Association of SNP 403621 with chloroquine resistance in monoclonal infections.

<img width="704" height="458" alt="image" src="https://github.com/user-attachments/assets/2af2de2b-92c8-4ac5-b21e-3b2fb5a0773e" />

### IMPORTANT: If Running Tool Without Example Data

You can run the tool from the `functions` folder. If copying files into a different folder, make sure `locus_zoom.R` and `generate_plot.R` are in the same folder when running tool.





