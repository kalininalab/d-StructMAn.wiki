The central functionality of StructMAn is to perform a structural classification of all queried positions.  
The classification is based on the combined structural annotations of all mapped structures. The criteria determining the classification are the solvent accessibility of the mapped residues of the queried position and the potential of forming an interaction with other molecules including other protein chains, DNA, RNA, metal ions and low molecular weight molecules.  
There are 45 classes divided into four different types of classes:
### 1. Non-interaction classes
If there is no potential interaction the queried position is classified by there solvent accessible area, leading to two cases: positions classified as lying on protein **Surface** or positions buried inside the protein **Core**.
### 2. Singular interaction classes
If there is one potential interaction, the queried position is classified by the type of that interaction and the distance to the interaction partner, distinguishing between normal **Interaction**s and **far Interaction**s. Resulting in ten different singular interaction classes, two for each of the five interaction types: **Protein**, **DNA**, **RNA**, **Metal** ions and other low molecular weight **Ligand**s.
### 3. Double interaction classes
If there are two potential classes, they could be combined to a **Double interaction** classification. DNA and RNA, as well as Metal and other low molecular weight ligands can not be combined, leading to 8*4 = 32 possible double interactions classes.
### 4. Unmapped classes
For all queried positions for which no structure could be mapped StructMAn uses IUPred v2.0a[REF] in order to distinguish between positions predicted to lie in a disordered region of the protein or to lie in a globular region of the protein. Whereas only the in first case StructMAn produces a classification in the form as **Disorder**ed positions.