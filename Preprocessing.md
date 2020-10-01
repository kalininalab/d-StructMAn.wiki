The preprocessing steps act as a connection between the given input and the actual pipeline. It includes the following functionalities:  
1. Sanity tests of the input, for example, are the given positions inside the corresponding sequence?  
2. Mapping of protein identifiers. Since StructMAn accepts different types of protein identifiers as input ([see](https://github.com/sanjaysrikakulam/structman/wiki/Simple-Mutation-List-Format)), they are internally all mapped to [Uniprot-AC](https://www.uniprot.org/help/accession_numbers) identifiers and identical proteins given with different types of identifiers are grouped together.
3. The amino acid sequences of the given proteins are collected from [Uniprot](https://www.uniprot.org/).
4. Bigger inputs are dissected into chunks that are processed in a serial fashion in order to control the memory consumption of the pipeline.  

The sequences obtained from step three are used in the following [structure search](https://github.com/sanjaysrikakulam/structman/wiki/Structure-search). 