https://www.epa.gov/chemical-research/toxicity-estimation-software-tool-test

T.E.S.T. is a quantitative Structure Activity Relationship (QSAR) model developed by the EPA to predict toxicity.  It relies on Tanimoto coefficients to estimate similarity between molecular graphs.  There are multiple ways that T.E.S.T. predicts toxicity as outlined below.  For clinical trials, T.E.S.T.'s estimates of oral toxicity LD50, Ames mutagenicity, and developmental toxicity are most useful.

Definitions-
Oral LD50 is the amount of chemical mg/kg body weight that kills half of rats when they are given a drug orally.  T.E.S.T. estimates oral toxicity using the Chem IDPlus database.

Developmental toxicity- The models were trained on data from the TERIS and CAESAR project.

Ames mutagenicity- A mutagen induces revertant colony growth in Salmonella typhimurium

T.E.S.T. uses Java's CDK Development Kit to calculate molecular descriptors.
Measures of Similarity Used By T.E.S.T.:

-hierarchial- This method forms clusters from the training set, comes up with a descriptor for each
-single model method- linear regression using a single linear model
-group contribution method- multiple linear regression based on fragment counts
-nearest neighbor method- take an average of the three most similar chemicals
-consensus method-takes an average of the methods above

These 6 scores are combined to give a weighted score.  A score of greater than .5 is determined to be significant.  

The predictions made by the model were compared to results from the validation set.  

Oral LD50- 
hierarchial clustering - .578
nearest neighbor- .557
consensus - .633

Developmental Toxicity-
hierarchial- .72
single model- .73
nearest neighbor- .795
consensus - .772

Ames-
hierarchial- .76
nearest neighbor- .77
consensus - .77





