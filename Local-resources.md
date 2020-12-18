StructMAn can make use of locally stored databases and use programs that require an user-specific license.

# Local databases
## The Protein Data Bank - PDB
The functionalities of StructMan would be unthinkable without the structural information stored in the [PDB](https://www.rcsb.org/). While StructMAn is capable of retrieving all necessary information directly online from the PDB, it is beneficial for the computation time and the network load to use a local instance of the PDB. This instance has to be stored in _structman/resources/_. It can be automatically downloaded there using:  
`./structman.py update pdb`  
One should prepare around 100Gb of storage size for the PDB.

## Residue Interaction Network Databank - RINdb

# Licensed programs
## IUpred