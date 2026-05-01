You must have three bed files generated from your genotype VCF results. This can be done through PLINK via the genotypic data provided in a separate wiki page, but we have provided our own in the `LD_Bed` folder.

Select the desired chromosome from `Pfalciparum_gene_list.txt`. This must be an exact match to the name present in the row/column (i.e. Pf3D7_10_v3 selects chromosome 10). Select your desired base pair range via the --from-bp and --to-bp arguments, which must a valid range within the chromosome. Set a range of 50-1000 for the --ld-window-kb argument. 

To select your lead SNP (--ld-snp), navigate to the `LD_Bed` folder, `bed_file.bim`, or your own .bim file. Select a SNP from the list in the .bim file, making sure that it is on the same chromosome you chose from the gene list, and that it exists within the base pair range you selected.

You must change directory into the plink folder you created when unzipping plink. If using plink a different way, ignore this.

ATTENTION: You must unzip the bed_file.zip into the LD_bed folder before proceeding to generate your own bed file.

Example terminal code: 

```{bash}
cd plink
./plink --bfile /home/user/Plasmodium-LocusZoom/LD_Bed/bed_file --allow-extra-chr --chr Pf3D7_07_v3 --from-bp 300000 --to-bp 500000 --r2 --ld-window 100000000 --ld-window-kb 500 --ld-window-r2 0 --ld-snp Pf3D7_07_v3:403621 --keep-allele-order --out /home/user/LD_files/LDfile
```

NOTE: File paths differ based on where your directories are and if you are using our LD bed files. The code displayed above is an example.

If calling plink differently or if you want to streamline generating the LD, we have provided a `.sh` script in the `functions` folder for you to use.

```{bash}
cd functions/
bash extractLD_bfile.sh plink_path bfile_prefix chr pos_start pos_end top_snp window_kb out_file
```

Generating the LD using our scripts generates three files: .log, .nosex, .ld

The file you will generate and use for LocusZoom is `.ld`. The other files are unnecessary for LocusZoom. To verify it generated correctly, view and confirm that the SNP_A column is the SNP you specified, and the r2 (R-Squared) column values are reasonable.

Now you are ready to plot. Go to the LocusZoom plotting page of this wiki to continue.