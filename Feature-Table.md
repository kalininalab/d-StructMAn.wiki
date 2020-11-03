The **features table** is an additional file StructMAn produces. It is a tab-separated table file. Each row represents the computed results around one amino acid position of one queried protein. Compared to the [classification table](https://github.com/sanjaysrikakulam/structman/wiki/Classification-table) it contains more specific results and values. The results listed in this table can be used to assist machine learning methods that focus on amino acids or point mutations. It can list results specific for queried amino acid positions as well as for queried point mutations. In the following, all its columns are explained:
| Name | Description |
| ---- | ----------- |
| Protein (Uniprot-Ac or PDB-Id:Chain-Id) | The ID of the queried protein that contains the corresponding position. |
| WT Amino Acid | The one-letter amino acid type of the wildtype version of the query. |
| Position | The position of the queried mutation in the sequence of the query. |
| Mut Amino Acid | The one-letter amino acid type of the mutated version of the query. |
| AA change | A combination of _WT Amino Acid_, _Position_, and _Mut Amino Acid_. |
| Tags | The tags given in by the input of the query. When doing supervised machine learning this can be used to add the target value. |
| Distance-based classification | The classification based on euclidean distance calculations. |
| Distance-based simple classification | A simplified version of the distance-based classification. |
| RIN-based classification | The classification based on residue interaction networks. |
| RIN-based simple classification | A simplified version of the RIN-based classification. |
| Classification confidence | A confidence value for the classification based on how many structures went into the classification, the overall quality of these structures, and the consistency of the information from different structures. |
| Structure location | The location of the queried position. Either on the __Surface__ of the protein or in the __Core__ of the protein. This is an aggregated result from analyzing the solvent access of all mapped residues. |
| Amount of mapped structures | The number of structures the queried position could be mapped to. |
| Secondary structure assignment | The aggregated secondary structure assignment obtained by a majority vote of the secondary structure assignments done by DSSP of all mapped residues. |
| IUPred value | Aggregated disorder score by IUpred2a. |
| Region structure type | Aggregated structure type: disordered region or globular region. |
| Modres score | Aggregated score for the tendency of the queried position to get post-translationally modified. |
| Modres probability | Propensity of all mapped residues being post-translationally modified. |
| Phi | Aggregated phi angle. |
| Psi | Aggregated psi angle. |
| KD mean | The difference in Kyte-Doolittle (KD) hydropathy score of the wildtype residue and the mutated residue. |
| Volume mean | The difference in van-der-Waals volume of the wildtype residue and the mutated residue. |
| Chemical distance | Value of substitution in the chemical distance substitution matrix based on .|
| Blosum62 | Value of substitution in the Blosum62 substitution matrix. |
| Aliphatic change | Boolean denoting a change in the aliphatic class of the substitution. |
| Hydrophobic change | Boolean denoting a change in the hydrophobic class of the substitution. |
| Aromatic change | Boolean denoting a change in the aromatic class of the substitution. |
| Positive charged change | Boolean denoting a change in the positive charged class of the substitution. |
| Polar change | Boolean denoting a change in the polar class of the substitution. |
| Negative charge change | Boolean denoting a change in the negative charge class of the substitution. |
| Charged change | Boolean denoting a change in the charged class of the substitution. |
| Small change | Boolean denoting a change in the small class of the substitution. |
| Tiny change | Boolean denoting a change in the tiny class of the substitution. |
| Total change | The sum of all class changes of the substitution. |
| B Factor | |
| AbsoluteCentrality | |
| LengthNormalizedCentrality | |
| MinMaxNormalizedCentrality | |
| AbsoluteCentralityWithNegative | |
| LengthNormalizedCentralityWithNegative | |
| MinMaxNormalizedCentralityWithNegative | |
| AbsoluteComplexCentrality | |
| LengthNormalizedComplexCentrality | |
| MinMaxNormalizedComplexCentrality | |
| AbsoluteComplexCentralityWithNegative | |
| LengthNormalizedComplexCentralityWithNegative | |
| MinMaxNormalizedComplexCentralityWithNegative | |
| Intra_SSBOND_Propensity | |
| Inter_SSBOND_Propensity | |
| Intra_Link_Propensity | |
| Inter_Link_Propensity | |
| CIS_Conformation_Propensity | |
| CIS_Follower_Propensity | |
| Inter Chain Median KD | |
| Inter Chain Distance Weighted KD | |
| Inter Chain Median RSA | |
| Inter Chain Distance Weighted RSA | |
| Intra Chain Median KD | |
| Intra Chain Distance Weighted KD | |
| Intra Chain Median RSA | |
| Intra Chain Distance Weighted RSA | |
| [neighbor, short, long, ligand, ion, metal, Protein, DNA, RNA, Peptide] score | |
| [neighbor, short, long, ligand, ion, metal, Protein, DNA, RNA, Peptide] degree | |
| [neighbor, short, long, ligand, ion, metal, Protein, DNA, RNA, Peptide] H-bond score | |