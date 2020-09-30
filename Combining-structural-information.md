An important asset of StructMAn is its ability to combine the structural information from different annotated experimentally resolved protein structures. Here it is important to have a [quality measure](https://github.com/sanjaysrikakulam/structman/wiki/Quality-measure-for-sequence-to-structure-annotations) for each protein sequence to protein structure annotation. With such a measure one can combine any numerical value (as a result of an individual structural analysis) using the following formula:  
![Weighting formula](images/weighting.PNG),
> ,where:  
> q<sub>i</sub> is the quality score of the structure annotation i  
> d<sub>i</sub> is the individual numerical value from the analysis of the structure annotation i  
> D is the set of all structure annotations for one input  
