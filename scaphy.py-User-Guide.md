## Input Files

Make sure you have the fasta file for your scaffolds, the psl_file from the GMAP mapping (set to BLAT output) of annotated genes onto your genome and the reference gff3 file which includes all the annotations for the current reference genome (in our case from phytozome).

Specify the paths to these 3 files in the header of the scaphy.py script:
```bash
## Fasta files where the scaffold sequences are included (Can be entire genome fasta, or a fasta file that contains only the scaffold sequence you want to plot)
# Needed to draw scaffolds with their gaps

reference_fasta_file = "../Data/Genome_sequences/example_assembly.fa"

## GMAP output files (set to BLAT output => .psl) that has the gene mappings from the public reference genome onto your fasta file which includes the specified scaffolds
# The paths should be relative to where this script is... or absolute paths
ref_psl_file = "../Data/Gene_BLAT_mappings/example.psl"

# Reference genome information file (.gff3) from Phytozome
reference_gff_file = "../Data/Reference_genome_info/example.gff3"
```

Then you can also specify a few other parameters such as how many N's have to be present in a gap in order to draw it on the scaffolds (default is 100). In order to see the gaps, this software has to make the marks thick enough to be seen, so the smallest marking size is about ~200 Base Pairs in size. Therefore you shouldn't mark every 'N' because that would mark the whole scaffold red if there is a single N every 200 BPs. 

Then you specify the names of the scaffolds that you want to plot. As well as which of those scaffolds need to be inverted (just do it once without inverted any scaffolds, and then see which ones should be inverted for a better plot).

Lastly, when you have a plot that you want to get nicer looking, you can specify manual plotting parameters in 'manual_plotting' (For the automatic option, just leave the manual_plotting parameter blank):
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
simply un-comment this dictionary and specify the names of the scaffolds you want to plot together with their x-offset-positions, y-positions (vertical pointer) and the color of the gene lines.

Then go into the Scripts directory and run the script:
```bash
cd path/to/Scripts
python scaphy.py
```

The output will be saved with the current time in the Output directory. ALL DONE!

**The first time this script runs, it makes a database of your reference .gff file. This may take a few minutes, but if you use the same gff file again, this step will automatically be skipped.**
