The **simple mutation list format** is the default input format for StructMAn. It is a space or tab-separated text file format.
It consists of three columns:
### 1. Protein Id column
The first columns have to contain one of the following protein Ids encoding the query protein.
1. [Uniprot-AC](https://www.uniprot.org/help/accession_numbers),for example:  
  `P04637`  
Those can also be isoform-specific:  
`P04637-2`
2. [Uniprot-ID](https://www.uniprot.org/help/entry_name), for example:  
`P53_HUMAN`
3. [Refseq-protein-ID](https://www.ncbi.nlm.nih.gov/books/NBK21091/table/ch18.T.refseq_accession_numbers_and_mole/?report=objectonly) (NP_), for example:  
`NP_000537.3`
4. [PDB-ID](https://pdb101.rcsb.org/learn/guide-to-understanding-pdb-data/dealing-with-coordinates):[Chain-Id] (Enables using the amino acid sequence given by the backbone of any PDB structure as the input sequence. **This changes the format of the second column**), for example:  
`4HJE:A`
### 2. Position column
The position column has to be of the following format:  
`[One letter amino acid code][Integer value][One letter amino acid code]`  
The first one letter code represents the amino acid of the given position in the wild type. The correctness of this is checked by StructMAn and is replaced if necessary. One can also just give an `X`, the correct amino acid will then be looked up.  
The integer value represents the index of the query position in the given query protein sequence.  
The second one-letter amino acid code can be used to annotate an amino acid substitution of a given position and represents the amino acid in the mutated sequence. This is optional, it can be left empty if only the position independent from any amino acid substitutions should be annotated.  
If the first column contains a PDB-ID, then one has to include a `_` between the position and the mutant amino acid. This allows giving an insertion code (column 27 of [PDB format](https://www.wwpdb.org/documentation/file-format-content/format33/sect9.html)) together with the position.  
  
**The whole second column can be left empty, resulting in StructMAn to annotate all positions of the query protein.**

### 3. Tag column
In this column, one can add arbitrary tags for the position. One can add any number of tags separated by `,`. The results later will be aggregated by all given tags. Further one can give tags in the form of values, using the following scheme:  
`#[tag_name]:[value]`  
for example:  
`#effect:0.773`

### Example:
    P03023	T329	other
    TP03023
    O88425		
    P03023	T329E	damaging,#count:3
    P03023	T329Q	damaging,#count:2
    P03023	T329K	damaging,#count:4
    P03023	T329R	other
    Q9Q288	P1L	other
    Q9Q288	P1H	other
    Q9Q288	Q2	other
    Q9Q288-2	I3L	other
    Q9Q288-2	I3N	other
    NP_056480	X13	damaging
