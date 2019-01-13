## Input Files

Make sure you have the fasta file for your scaffolds, the psl_file from the BLAT mapping of annotated genes onto your genome and the reference gff3 file which includes all the annotations for the current reference genome (in our case from phytozome).

Specify the paths to these 3 files in the header of the scaphy.py script:
```bash
## Fasta files were the scaffold sequences are included (Can be entire genome files, or just fasta files that contain the scaffold sequence)
# Needed to draw scaffolds with their gaps

reference_fasta_file = "../Data/Genome_sequences/TME3_draft.fasta"

## BLAT output files (.psl) that includes gene mappings onto the genome which includes the specified scaffolds
# The paths should be relative to where this script is... or absolute paths
ref_psl_file = "../Data/Gene_BLAT_mappings/TME3_BNG_plus_notscaff.psl"

# Reference genome information file (.gff3) from Phytozome (I deleted the first 3 header rows for simplicity)
reference_gff_file = "../Data/Reference_genome_info/Mesculenta_305_v6.1.gene.gff3"
```

Then you can also specify a few other parameters such as how many N's have to be present in a gap in order to draw it on the scaffolds (default is 100).

Then you specify the names of the scaffolds that you want to plot. As well as which of those scaffolds need to be inverted (just do it once without inverted any scaffolds, and then see which ones should be inverted for a better plot).

Lastly, when you have a plot that you want to get nicer looking, you can specify manual plotting parameters in 'manual_plotting':
```bash
manual_plotting = {'Super-Scaffold_1022': {"x_offset":1000000,
                                           "vertical_pointer": -100,
                                           "line_color": 'b'},
                   'Super-Scaffold_44': {"x_offset":1000000,
                                         "vertical_pointer": 100,
                                         "line_color": 'r'},
                   '000979F': {"x_offset":2000000,
                               "vertical_pointer": -200,
                               "line_color": 'b'}
                   }
```
simply un-comment this dictionary and specify the names of the scaffolds you want to plot together with their x-positions, y-positions (vertical pointer) and the color of the gene lines.

Then simply go into the Scripts directory and run the script:
```bash
cd path/to/Scripts
python scaphy.py
```

The output will be saved with the current time in the Output directory. ALL DONE!
