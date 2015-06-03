#SLiMscape
SLiMScape, a <a href="http://www.cytoscape.org/">Cytoscape</a> plugin, is a platform for performing short linear motif analyses of protein interaction networks by integrating motif discovery and search tools in a network visualization environment. This aims to aid in the discovery of novel short linear motifs, as well as visualisation of the distribution of known motifs.

##Installation
To install, simply navigate to the <a href="http://apps.cytoscape.org/apps/slimscape">Cytoscape App Store</a> and click the install button. This will add the app to your local Cytoscape version.

##Input
The minimum input for SLiMScape is an interaction network which contains a <a href="http://www.uniprot.org/">Uniprot</a> attribute for each node OR a run ID from the UNSW servers. At the moment, the name of the node needs to be its <a href="http://web.expasy.org/docs/userman.html#ID_line">Uniprot ID</a> or <a href="http://www.uniprot.org/help/accession_numbers">Accession Number</a> for the server to know what to do with it.

An example input with Uniprot IDs is:
<table>
<tr><td>name</tr></td>
<tr><td>P54253</tr></td>
<tr><td>O35147</tr></td>
<tr><td>Q61337</tr></td>
<tr><td>P04049</tr></td>
<tr><td>Q99683</tr></td>
<tr><td>Q9EPK5</tr></td>
</table>

An example input with a run ID is:
<table>
<tr><td>Run ID:</td><td>15020400003 (SLiMProb run)</td></tr>
</table>

More specific documentation for each program is available on the program page.

Once a search has been completed, the nodes that contain SLiMs will change from the default blue circles to red diamonds. The rest of the nodes will remain as they were.

If you want to pre generate a job on the Slimsuite servers, you can do that from <a href="http://rest.slimsuite.unsw.edu.au/">here</a>. If you do this, you can input the generated run ID to Cytoscape, and a graph will be generated for you! It's also handy for larger jobs that may take a while to finish.