## What is 'scaphy' and 'scaco'

**scaphy.py** (Scaffold to Physical Reference Mapping)
-- 
scaphy is a tool to visualize scaffolds in relation to a reference genome assembly. Specifically, it draws gaps within the scaffolds (esspecially helpful for BioNano assisted scaffolds) and draws mappings to a reference chromosome whenever the genes match. It also highlights when a gene is on the scaffold that is not on the specified chromosome on the reference genome (meaning you have probably anchored a new contig).

Here is an example output:
![example scaphy output](https://github.com/pbieberstein/SCEVT/blob/master/documentation/scaphy_example_output.png)

[How to use](https://github.com/pbieberstein/SCEVT/wiki/scaal.py-User-Guide)


**scaco.py** (Scaffold Comparison) 
--
[How it Works]
scaco directly compares two scaffolds based on gene annotations. It highlights and maps which genes are similar on the two scaffolds, and also highlights which genes are present on one but not the other. Additionally, it also plots the gaps within the scaffolds.

Here is an example output:
![example scaco output](https://github.com/pbieberstein/SCEVT/blob/master/documentation/scaal_example_output.png)
[How to use](https://github.com/pbieberstein/SCEVT/wiki/scaco.py-User-Guide)







