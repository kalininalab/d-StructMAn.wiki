The central functionality of StructMAn is to perform a structural classification of all queried positions.  
The classification is based on the combined structural annotations of all mapped structures. The criteria determining the classification are the solvent accessibility of the mapped residues of the queried position and the potential of forming an interaction with other molecules including other protein chains, DNA, RNA, metal ions and low molecular weight molecules.  
There are four different types of classes:
### 1. Non-interaction classes
If there is no potential interaction the queried position is classified by there solvent accessible area, leading to two cases: positions classified as lying on protein **Surface** or positions buried inside the protein **Core**.
### 2. Singular interaction classes:
If there is one potential interaction, the queried position is classified by the type of that interaction and the distance to the interaction partner, distinguishing between normal **Interaction**s and **far Interaction**s. Resulting in ten different singular interaction classes, two for each of the five interaction types: **Protein**, **DNA**, **RNA**, **Metal** ions and other low molecular weight **Ligand**s.
### 3. Double interaction classes: