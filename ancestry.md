# BIOL 443 | A mystery sample in the 1000 Genomes Project

You have chromosome 22 genotypes from individuals in the 1000 Genomes Project. The reference samples and one mystery sample are provided in separate VCFs. Merge them, then use **principal component analysis (PCA)** to determine which reference group the mystery sample clusters closest to. Show where it falls on your plot, explain what supports your conclusion, and describe how confident you are.

## 1. Set up your working directory on Anvil

Sign in to [Anvil Open OnDemand](https://ondemand.anvil.rcac.purdue.edu/) and choose **Clusters → Anvil Shell Access**. Run the shell commands in that browser terminal.

```bash
cd /anvil/projects/x-bio260488
mkdir -p "$USER/ancestry"
cd "$USER/ancestry"
pwd
```

The shell replaces `$USER` with your Anvil username. Your job script and output files will go in your own `ancestry` folder. The class shares the two input VCFs and their indexes.

## 2. Create your merge and PCA job script

Open a new file in `vi`:

```bash
vi plink.slurm
```

Press **i**, paste the script below, and replace the email address with your own. Press **Esc**, type **:wq**, and press **Enter** to save.

```bash
#!/bin/bash
#SBATCH --job-name=ancestry-pca
#SBATCH --partition=shared
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=01:00:00
#SBATCH --mail-user=jparedes@svsu.edu
#SBATCH --mail-type=END,FAIL

set -e
module load biocontainers/default
module load plink/1.90b6.21

module load bcftools

data_dir=/anvil/projects/x-bio260488/week14/ancestry-data

# Merge the reference samples and mystery sample into one VCF.
bcftools merge -m none -Oz -o chr22_merged.vcf.gz \
  "$data_dir/reference.vcf.gz" "$data_dir/mystery.vcf.gz"

vcf=chr22_merged.vcf.gz

# Keep common, biallelic SNPs and convert the VCF to PLINK format.
plink --vcf "$vcf" --biallelic-only strict --snps-only just-acgt \
  --maf 0.05 --make-bed --threads 4 --out chr22

# Identify a set of SNPs with less redundancy among nearby markers.
plink --bfile chr22 --indep-pairwise 50 5 0.2 \
  --threads 4 --out chr22_pruned

# Calculate 10 principal components using the retained SNPs.
plink --bfile chr22 --extract chr22_pruned.prune.in \
  --pca 10 --threads 4 --out chr22_pca
```

| Step | What it does |
|---|---|
| Request resources | Slurm reserves 4 CPUs, 8 GB of memory, and up to one hour for the job. |
| Merge samples | BCFtools combines the sample columns from the two indexed VCFs. Both inputs come from the same chromosome 22 dataset and use the same variant sites. |
| Filter and convert | PLINK keeps two-allele SNPs with a minor allele frequency of at least 5% and saves them in its binary format. |
| Prune correlated SNPs | Nearby SNPs can carry similar information. Pruning produces a list of markers with less redundancy. |
| Run PCA | PLINK uses the retained SNPs to calculate 10 coordinates for each sample. The plot uses the first two, PC1 and PC2. |

## 3. Submit the job and check the outputs

From your `ancestry` folder, run:

```bash
sbatch plink.slurm
squeue -u "$USER"
```

Save the job ID printed by `sbatch`. In the queue, **PD** means pending and **R** means running. Slurm is configured to email you when the job ends or fails. Once the job leaves the queue, confirm that the merged VCF and PCA output are present:

```bash
ls -lh chr22_merged.vcf.gz chr22_pca.eigenvec
```

The `.eigenvec` file contains the PCA coordinates. If either file is missing, check `slurm-<jobID>.out` in your working folder, replacing `<jobID>` with the number you saved.

## 4. Make your PCA plot in R on Anvil

Stay in your `ancestry` folder and run:

```bash
module load r
Rscript --version
vi plot_ancestry.R
```

Paste the R code below and save with **Esc**, **:wq**, then **Enter**. R reads the shared sample panel directly from the class data directory. The code matches samples by ID, colors the reference groups, and marks the mystery sample with a black star.

```r
pcs <- read.table("chr22_pca.eigenvec", stringsAsFactors = FALSE)
names(pcs)[1:4] <- c("FID", "sample", "PC1", "PC2")

panel <- read.delim(
  "/anvil/projects/x-bio260488/week14/ancestry-data/student_panel.tsv",
  stringsAsFactors = FALSE
)
pcs$group <- panel$superpopulation[match(pcs$sample, panel$sample)]

colors <- c(
  AFR = "#0072B2", AMR = "#D55E00", EAS = "#009E73",
  EUR = "#CC79A7", SAS = "#E69F00"
)

reference <- pcs$group %in% names(colors)
mystery <- which(pcs$group == "Mystery")
stopifnot(length(mystery) == 1)

pdf("ancestry_pca.pdf", width = 8, height = 6)
plot(pcs$PC1, pcs$PC2, type = "n", xlab = "PC1", ylab = "PC2",
     main = "1000 Genomes reference samples and the mystery sample")
points(pcs$PC1[reference], pcs$PC2[reference],
       col = colors[pcs$group[reference]], pch = 16, cex = 0.65)
points(pcs$PC1[mystery], pcs$PC2[mystery], pch = 8, cex = 2)
legend("topright", legend = c(names(colors), "Mystery"),
       col = c(colors, "black"), pch = c(rep(16, length(colors)), 8),
       bty = "n")
dev.off()
```

Back at the shell prompt, run the saved script and check for the PDF:

```bash
Rscript plot_ancestry.R
ls -lh ancestry_pca.pdf
```

Download `ancestry_pca.pdf` from your working folder using the Open OnDemand file browser.

| Plot label | Meaning |
|---|---|
| AFR | African |
| AMR | Admixed American |
| EAS | East Asian |
| EUR | European |
| SAS | South Asian |
| Mystery | Sample with its population label hidden |

## 5. Interpret the mystery sample

Submit your PCA plot and a short interpretation.

1. Which reference group does the black star cluster closest to?
2. What features of the plot support your answer? Is the star inside a cluster, near its edge, or between clusters?
3. How confident are you? Explain how using chromosome 22 and the available reference groups limits your conclusion.


