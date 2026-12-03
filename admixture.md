# BIOL 443 | Estimate the mystery sample’s ancestry proportions

Use supervised ADMIXTURE on the LD-pruned chromosome 22 SNPs from your PCA lab. You will estimate how the mystery sample’s genotypes fit four reference components and compare the result with your PCA plot.

These are chromosome 22 estimates under a four-reference model. A genome-wide estimate would require markers across the autosomes. This model has no dedicated Indigenous American reference component.

## 1. Check your inputs

Open Anvil Shell Access and go to the folder where you ran PLINK. Check for these four files:

```bash
ls -lh chr22.bed chr22.bim chr22.fam chr22_pruned.prune.in
```

The first three files hold genotypes, variant information, and sample IDs. The last file lists the SNPs that passed LD pruning. The job reads the class sample panel directly from the shared folder.

## 2. Write the Slurm script

Run **vi admixture.slurm**, press **i**, and paste the script below. Press **Esc**, type **:wq**, and press **Enter** to save.

```bash
#!/bin/bash
#SBATCH --job-name=ancestry-percent
#SBATCH --partition=shared
#SBATCH --cpus-per-task=4
#SBATCH --mem=8G
#SBATCH --time=01:00:00
#SBATCH --mail-user=jparedes@svsu.edu
#SBATCH --mail-type=END,FAIL

set -euo pipefail

module load biocontainers/default
module load plink/1.90b6.21
module load admixture/1.3.0

panel=/anvil/projects/x-bio260488/week14/ancestry-data/student_panel.tsv

# Make a copy of the PLINK dataset with a unique ID for each SNP.
cp chr22.bed chr22_unique.bed
cp chr22.fam chr22_unique.fam
awk 'BEGIN { OFS="\t" } { $2 = $1 ":" $4 ":" NR; print }' \
  chr22.bim > chr22_unique.bim

# Rerun LD pruning using the new SNP IDs.
plink --bfile chr22_unique --indep-pairwise 50 5 0.2 \
  --threads 4 --out chr22_unique_pruned

# Read the tab-separated panel and match IDs in the PLINK .fam file.
awk '
  NR == FNR {
    split($0, fields, "\t")
    group[fields[1]] = fields[3]
    next
  }
  group[$2] ~ /^(AFR|EAS|EUR|SAS|Mystery)$/ { print $1, $2 }
' "$panel" chr22_unique.fam > ancestry.keep

if [[ ! -s ancestry.keep ]]; then
  echo "No sample IDs matched between student_panel.tsv and chr22_unique.fam." >&2
  exit 1
fi

# Keep the selected samples and the SNPs retained after LD pruning.
plink --bfile chr22_unique --keep ancestry.keep \
  --extract chr22_unique_pruned.prune.in --make-bed \
  --threads 4 --out chr22_ancestry

# Write one label per sample in the new .fam order.
# A dash marks the mystery sample.
awk '
  NR == FNR {
    split($0, fields, "\t")
    group[fields[1]] = fields[3]
    next
  }
  { print (group[$2] == "Mystery" ? "-" : group[$2]) }
' "$panel" chr22_ancestry.fam > chr22_ancestry.pop

# Estimate proportions using four reference components and four threads.
admixture --supervised chr22_ancestry.bed 4 -j4

# Identify the components from the reference rows and report percentages.
tmp=$(mktemp)
if paste chr22_ancestry.pop chr22_ancestry.4.Q | awk '
  BEGIN { OFS = "\t" }
  {
    if (NF != 5) { bad = 1; next }
    if ($1 == "-") {
      unknown++
      for (i = 2; i <= 5; i++) mystery[i] = $i
    } else {
      best = 2
      for (i = 3; i <= 5; i++) if ($i > $best) best = i
      if ($best < 0.99 || (best in label && label[best] != $1)) bad = 1
      label[best] = $1
    }
  }
  END {
    if (bad || unknown != 1 || length(label) != 4) {
      print "Could not verify the component labels or mystery row." > "/dev/stderr"
      exit 1
    }
    print "Reference_group", "Estimated_percent"
    for (i = 2; i <= 5; i++) printf "%s\t%.2f\n", label[i], 100 * mystery[i]
  }
' > "$tmp"; then
  mv "$tmp" mystery_chr22_ancestry.tsv
else
  rm -f "$tmp"
  exit 1
fi
```

| Part of the script | What it does |
|---|---|
| **Select samples** | Keeps AFR (African), EAS (East Asian), EUR (European), and SAS (South Asian) references plus the mystery sample. AMR (Admixed American) was shown in the PCA but is excluded from this run because the supervised model assigns each labeled reference sample to a single component. |
| **Subset genotypes** | Creates a new PLINK dataset with the selected samples and the SNPs retained after LD pruning. |
| **Write the population file** | Writes one label per sample in the exact order of the new .fam file. A dash tells ADMIXTURE to estimate that sample’s proportions. |
| **Estimate proportions** | Fits four components in supervised mode. The .Q file contains one row per sample and one column per component. |
| **Label the results** | Uses the known reference rows to identify the four .Q columns, then converts the mystery sample’s proportions to percentages. |

## 3. Submit the job and read the result

```bash
sbatch admixture.slurm
squeue -u "$USER"
```

Record the job ID. Once the job leaves the queue, check the result:

```bash
cat mystery_chr22_ancestry.tsv
```

If the file is missing, check the Slurm log. Replace **JOB_ID** with the number from **sbatch**.

```bash
tail -n 30 slurm-JOB_ID.out
```

## 4. Check your understanding

1. What do **-e**, **-u**, and **pipefail** do in **set -euo pipefail**? Give one example of a failure that should stop this job.
2. What does **--extract chr22_pruned.prune.in** select? What does **--keep ancestry.keep** select?
3. What does the dash in **chr22_ancestry.pop** mean? Why must the rows of that file match the order of **chr22_ancestry.fam**?
4. What does the **4** in the ADMIXTURE command specify? How is it different from **-j4**?
5. Report the four estimated percentages. Does the largest component agree with the mystery sample’s position on your PCA plot? Explain using both outputs.
6. Why should you describe these as chromosome 22 estimates under a four-reference model? How might your interpretation change if you used SNPs from all autosomes or added another reference component?

Submit the percentage table and your answers.
