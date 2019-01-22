http://sea.bkslab.org/

The Similiarity Ensemble Approach (S.E.A.) uses similarity scores among ligand sets from SMILES to make predictions. There are 65,000 ligands matched with drug targets from the MDDR database which the server relies upon to make predictions.  The Shoichet Laboratory found that proteins may be related by their ligands.  Two similar molecules may have similar properties.  However, similar chemicals (as measured using a Tanimoto coefficient) can bind proteins with dissimilar sequence or structural similarity.  This can lead to potential side effects.  There are some exceptions though.  Sometimes a small change in a molecule can make a significant difference in binding affinity.  

They calculated a maximum tanimoto similarity between two SMILES representations of molecules.  These scores go from 0 to 1, with 1 being identical.  A score of .6 or above is deemed significant.

The researchers then used a statistical model to rank the significance of each similarity score.  They compared annotations between 246 MDDR targets and annotations from Pubchem using the SEA search server.  When they tested their predictions in the lab, they found 3 drugs with novel targets they did not expect which the server found.  

The following statistical tests were used: Zscore, Pvalue of the Zscore, Qvalue (FDR corrected P value for significance across comparisons), and Evalue (Bonferooni correction across comparisons)

According to the authors, there is a 50% prediction success rate.
 
