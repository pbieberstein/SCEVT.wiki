## Having all the input files

Make sure you have the fasta files that contain the two scaffold sequences of the scaffolds that you want to compare. You also need the .psl (BLAT output) file of the annotated genes mapped onto your scaffolds.

Specify in the header of scaco.py the paths to these files:

```bash
# Fasta files were the scaffold sequences are included (Can be entire genome files, or just fasta files that contain the scaffold sequence)

reference_fasta_file = "../Data/Genome_sequences/haplotype_1_genome.fasta"

target_fasta_file = "../Data/Genome_sequences/haplotype_2_genome.fasta"


# BLAT output files (.psl) that includes gene mappings onto the fasta file which includes the specified scaffolds that you want to compare.
# The paths should be relative to where this script is... or absolute paths

ref_psl_file = "../Data/Gene_BLAT_mappings/haplotype_1_genome.psl"

target_psl_file = "../Data/Gene_BLAT_mappings/haplotype_2_genome.psl"
```

Next, set the other parameters such as the min number of N's in order for a gap to be plotted on the scaffold. Also, you can manually move the reference (top) or target (bottom) scaffold to the right or left via the x_offset parameters:

```bash
ref_scaff_x_offset = 0 # moving the reference scaffold to the left or right for nicer plots

target_scaff_x_offset = 300000 # moving the target scaffold to the left or right for nicer plots
```

Then specify the names of the two scaffolds that you want to compare (they have to be mentioned in the ref/target fasta file and ref/target .psl files, respectively):

```bash
ref_scaffold = 'Super-Scaffold_111'

target_scaffold = "Super-Scaffold_29"
```

Once you've plotted the scaffolds, and you need to invert one of them to get a better plot, simply set one of the inverting parameters to True:
```bash
# Whether you want to invert the reference or target scaffold:

invert_reference = True

invert_target = False
```


Last, go to the Scripts directory to run the script
```bash
cd path/to/Scripts
python scaco.py
```
The output will be located in the Output directory with scaco_timestamp.pdf

