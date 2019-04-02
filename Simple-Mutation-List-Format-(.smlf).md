The simple mutation list format is a space or tab separated text file format.
It consists of four columns:
### 1. Protein Id column
The first columns has to contain one of the following protein Ids encoding the query protein.
1. [Uniprot-AC](https://www.uniprot.org/help/accession_numbers)
2. [Uniprot-ID](https://www.uniprot.org/help/entry_name)
3. [Refseq-protein-ID](https://www.ncbi.nlm.nih.gov/books/NBK21091/table/ch18.T.refseq_accession_numbers_and_mole/?report=objectonly) (NP_)
### 2. Position column
The position has to be of the following form:  
`[One letter amino acid code][Integer value][One letter amino acid code]`
The first one letter code represents the amino acid of the given position in the wild type. The correctness of this is checked by StructMAn and is replaced if necessary. One can also just give an `X`, the correct amino acid will then be looked up.  
The integer value represents the number of the query position in the given query protein sequence.

### 3. Species Id column
### 4. Tag column

