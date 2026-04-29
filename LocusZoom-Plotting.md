### Information Regarding a Test Run using our Example for LocusZoom Plasmodium Falciparum Using Our Example Data

LocusZoom requires 3 files:

`example.assoc.log`: A logistic association file generated from your GWAS association test, via PLINK.

`Example.genes`: A genelist generated from an annotated genome file. More information regarding *P. falciparum* annotated genome can be found at: https://www.malariagen.net/resource/34/

`LD.ld`: A linkage disequillibrium measurement file generated from bed files. To generate your own, see the `README.md`.

All of these can be found in the `Example` folder.

### LD Script

NOTE: File paths differ based on your named directories and if you are using our LD files.

Chromosome: 7

SNP: 403621

Phenotype: Chloroquine resistance in monoclonal infections.

Code:

```{bash}
./plink --bfile /home/user/Plasmodium-LocusZoom/LD_Bed/bed_file --allow-extra-chr --chr Pf3D7_07_v3 --from-bp 200000 --to-bp 600000 --r2 --ld-window 100000000 --ld-window-kb 500 --ld-window-r2 0 --ld-snp Pf3D7_07_v3:403621 --keep-allele-order --out /home/user/testrunLD
```
### LocusZoom Run

`Rscript` `Rfile(runslocuszoom)` `associationfile` `ldfile` `leadSNP` `genefile` `secondarySNP` `bpoffset` `plottitle`

```{bash}
Rscript test.R example.assoc.log LD.ld Pf3D7_07_v3:403621 Example.genes Pf3D7_07_v3:404008 10000 SNP_403621_Association_With_Mono /home/user/Plasmodium-LocusZoom/Example/output.jpeg
```

### Example Run: Association of SNP 403621 with chloroquine resistance in monoclonal infections.

<img width="703" height="455" alt="image" src="https://github.com/user-attachments/assets/fa8d0e7e-00f4-4c32-ae3c-0d5f083a4c7b" />



