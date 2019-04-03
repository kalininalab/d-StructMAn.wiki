the statistics file is a tab separated table containing some basic statistics about the annotation of one input file. Each row in the table represents a subset of queried positions, the subsets are based on the [Tag column](https://github.com/sanjaysrikakulam/structman/wiki/Simple-Mutation-List-Format-(.smlf)#4-tag-column) given in the input file. One extra row is always present called `All` representing all given positions in the input file.
The table has 6 columns, as described in the following:
### 1. Tag
containing the name of tag defining the subset or `All`.
### 2. Total proteins
containing the total number of query proteins included in the subset.
### 3. Total positions
containing the total number of queried positions included in the subset.
### 4. Mapped positions
containing the total number and the fraction of queried positions, which got successfully mapped into at least one structure.
### 5. Unmapped, Disorder
containing the total number and the fraction of queried positions, which did not get mapped to any structure but are predicted by IUPred v2.0a[REF] to lie in a disordered region of the protein.
### 6. Unmapped, Globular
containing the total number and the fraction of queried positions, which did not get mapped to any structure but are predicted by IUPred v2.0a[REF] to lie in a globular region of the protein.
