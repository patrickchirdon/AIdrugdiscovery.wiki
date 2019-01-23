http://www.bprc.ac.cn/space

Anatomical Therapeutic Chemical (ATC) classification is the way the World Health Organization classifies uses for drugs according to organ system, therapeutic use, and chemical properties. 

https://en.wikipedia.org/wiki/Anatomical_Therapeutic_Chemical_Classification_System

The idea for the server is based on the idea that compounds with similar chemical properties may have similar medical uses.  The algorithm makes use of the following scores:

FP2 fingerprint similarity
Functional Group similarity
Target profile based similarity
Expression profile similarity
Side Effect profile similarity
STITCH similarity

Likelihood ratio of greater than one means the score has predictive ability.  
Each prediction is given a p value for significance.  
For the enrichment analysis, if the fraction of compounds belonging to the ATC code class is greater than the fraction of compounds in the control group, then the code is significantly enriched. M represents the number of compounds in the ATC code and N represents the number of compounds not belonging to the ATC code.  

These 6 scores had an area under the ROC curve of .946.
