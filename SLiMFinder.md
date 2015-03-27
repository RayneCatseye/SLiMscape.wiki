##SLiMFinder

![SLiMFinder Inputs Tree: follow any one branch.](https://raw.githubusercontent.com/RayneCatseye/SLiMscape/master/wikiImages/Slimfinder%20inputs.jpg)
SLiMFinder aims to discover new motifs in the selected protein interaction network by searching for statistically overrepresented sequences within a set of proteins.

It has no mandatory inputs other than a selection of graph nodes or a run ID. If a motif is found in a node, the node will change colour and shape. The specific motif is presented in an output table, along with the Uniprot ID and other data. 


###SLiMFinder Options

**Masking**
- Disorder Masking is used to mask residues which have an IUPred disorder score of less than 0.3
- Conservation Masking is used to mask residues which have a relative local conservation score of less than X.
- Feature Masking is used to mask residues which occur in features such as domains or transmembrane regions.

**SLiMChance**
- Probability Cutoff is the cutoff for returned motifs.

**Miscellaneous Options**
- Walltime is the maximum runtime of a single run.
- Custom parameters is used to add other command line arguments which can be found <a href="http://rest.slimsuite.unsw.edu.au/slimfinder">here</a>.


###Sample Output:
![Sample Output](https://raw.githubusercontent.com/RayneCatseye/SLiMscape/master/wikiImages/SlimfinderOutput.png)