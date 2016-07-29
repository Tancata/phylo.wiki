### Gene tree/species tree reconciliation with ALE

Align, trim lots of files at once:

`ls *fa | parallel muscle -in {} -out {.}.aln`

`ls *aln | parallel trimAl -in {} -automated1 -phylip -out {.}.phy`

Build ML trees for all gene family alignments. Use the *ufboot files for reconciliation.

`iqtree -s alignmentFile -m TEST -bb 1000 -wbtl`

or do many at once:

`ls *phy | parallel iqtree -s {} -m TEST -bb 1000 -wbtl`

Check gene trees contain only species tree names:

`python check_valid_species_names.py speciesTreeNewick geneTreeDir`

Edit names if necessary (e.g. with edit_tree_names.py):

`python edit_tree_names.py`

Convert Newick bootstrapped files to ALE files, run undated reconciliation:

```
ls *ufboot | parallel ALEobserve {}
ls *ale | parallel ALEml_undated speciesTree {}
```

Pull out relevant data from the reconciliation files for branch-wise analysis:

```
python build_DTL_table.py geneTreeDir/ > table.txt
```

Do some analysis :-)