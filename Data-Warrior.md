http://www.openmolecules.org/datawarrior/

This is a really useful tool to generate a chemical library very quickly based on a scaffold.

Click Chemistry --> create an evolutionary library --> select druglike

Then you can edit each of the molecules by hand so that they conform to your criteria.
Be sure to obtain the SMILES for each.  However, please note that when you create a new chemical library using SMILES, you will need to use the --gen3D option of open babel to get 3D coordinates if you want to do docking with Rosetta.