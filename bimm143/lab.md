# Class 11: Protein Structure Prediction with AlphaFold
Julie La

``` r
list.files(path="HIVPR_monomer_03c0b", full.names=T, pattern="*.pdb")
```

    [1] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb"
    [5] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb"

``` r
pdb_files <- list.files(path="HIVPR_monomer_03c0b", full.names=T, pattern="*.pdb")
pdb_files
```

    [1] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb"
    [5] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb"

``` r
library(bio3d)
```

    Warning: package 'bio3d' was built under R version 4.6.2

``` r
pdbs <- pdbaln(pdb_files, fit=TRUE, exefile = "msa")
```

    Reading PDB files:
    HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb
    HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIVPR_mono   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIVPR_mono   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIVPR_mono   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIVPR_mono   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIVPR_mono   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .        89 
    [Truncated_Name:1]HIVPR_mono   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNL
    [Truncated_Name:2]HIVPR_mono   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNL
    [Truncated_Name:3]HIVPR_mono   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNL
    [Truncated_Name:4]HIVPR_mono   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNL
    [Truncated_Name:5]HIVPR_mono   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNL
                                   *************************************** 
                                  51        .         .         .        89 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 89 position columns (89 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 89 non NA positions

``` r
range(rd)
```

    [1] 0.000 1.623

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](lab_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
# Change this for YOUR results dir name
results_dir <- "hivprdimer_23119/" 
```

``` r
# File names for all PDB models
pdb_files <- list.files(path="HIVPR_monomer_03c0b",
                        pattern="*.pdb",
                        full.names = TRUE)

# Print our PDB file names
basename(pdb_files)
```

    [1] "HIVPR_monomer_03c0b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIVPR_monomer_03c0b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIVPR_monomer_03c0b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIVPR_monomer_03c0b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb"
    [5] "HIVPR_monomer_03c0b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb"

``` r
library(bio3d)

# Read all data from Models 
#  and superpose/fit coords
pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb
    HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIVPR_monomer_03c0b/HIVPR_monomer_03c0b_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb 

``` r
# Read a reference PDB structure
pdb <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=pdb)
```

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = pdb): Length of input
    'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](lab_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
core <- core.find(pdbs)
```

     core size 88 of 89  vol = 2.858 
     core size 87 of 89  vol = 1.843 
     core size 86 of 89  vol = 0.913 
     core size 85 of 89  vol = 0.396 
     FINISHED: Min vol ( 0.5 ) reached

``` r
core.inds <- print(core, vol=0.5)
```

    # 86 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1     1   1      1
    2     3   3      1
    3     6  89     84

``` r
xyz <- pdbfit(pdbs, core.inds, outpath="corefit_structures")
```

calculate RMSF - how far apart each amino-acid is across all 5 AlphaFold
models

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](lab_files/figure-commonmark/unnamed-chunk-15-1.png)

\##2. HIV-PR Dimer

### RMSD

### RMSF

### Residue Conservation

Read the AF MSA

``` r
aln_file <- list.files(path="HIVPR_monomer_03c0b/",
                       pattern=".a3m$",
                        full.names = TRUE)
aln_file
```

    [1] "HIVPR_monomer_03c0b/HIVPR_monomer_03c0b.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
sim <- conserv(aln)
```

Plot this conservation result

``` r
plot(sim, typ="h")
```

![](lab_files/figure-commonmark/unnamed-chunk-18-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "-" "G" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-"

^ P .. DTGAD for 0.9 there will be D and G

### AF scores (pLDD & PAE score plots)

The pLDDT scores are stored in the PDB models “B-factor” col and in a
separate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=pdb)
```

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = pdb): Length of input
    'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
```

![](lab_files/figure-commonmark/unnamed-chunk-20-1.png)

``` r
#plot(m1.pdb$atom$b[m1.pdb$calpha], typ ="h")
```

### pLDDT & PAE score plots

## 3. My Find-A-Gene Sequence

MHSKKYKNLCKLCMNDCSRTHKNPYYDYSGALKCLEEAGDVGFMKHTTVPDSEKSKYELLCKNGTRKSVNDFATCHLAKVPAHAVVSRKDADLANRIWDMLQIAMKFSLFSSTNYKAKDLLFRDSTAKLVQIPKGTDSFLYLGAEYMSIVHSLQKAGPDIKRDAKEVKWCAVGQEETKKCDNWALSIHADSGKDKISWDNAPTVDDCIKKIMRKEADAMTLDGGELYTAGMCGLVPVMAEQYDEAKCSESGDTAASSYYAVAVVKNGTGFSWADLRGKKSCHTGMGRTAGWNVPMGLIHRDTNDCEFSKFFSESCAPGADEGSSLCKLCKGKDNVGVRKCKASTEELYYSYAGAFRCLVEGGGDVAFVKHTTVRENSDGNGPSWASALKSADFELLCLDNTTAPISQHLKCHLAKVPAHAVVTRPEMRDQVVAVLKDQESLFGNNGSDTGLFTMFQSKEGSNLLFKDSTKCLQEVIKGQSFKDFLGKEYYDAVTSLRQCSTSASELEKACTFHTCQQKV

### Read AF Models

### RMSD

### RMSF

### Residue Conservation

### AF scores (pLDDT & PAE score plots)
