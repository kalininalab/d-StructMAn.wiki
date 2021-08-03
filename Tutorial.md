## Step 1: Input preparation
The standard input format of StructMAn is called [simple mutation list format (.smlf)](https://github.com/kalininalab/d-StructMAn/wiki/Simple-Mutation-List-Format). It is a tab or space separated text file format containing the proteomic positions to be mapped and analyzed by StructMAn.

A simple example would be:

    P42212	H199P	#effect:0.15027231,damaging
    P42212	E213K	#effect:0.139314175,damaging
    P42212	G91S	#effect:0.138267339,damaging
    P42212	G91A	#effect:0.128775954,damaging
    P42212	L53Q	#effect:0.125059903,damaging
    P42212	Q184P	#effect:0.110399127,damaging
    P42212	H217P	#effect:0.099654973,damaging
    Q9Q288	P1L	other
    Q9Q288	P1H	other
    Q9Q288	Q2E	other
    Q9Q288	I3L	other
    Q9Q288	I3N	other
    Q9Q288	I3S	damaging

**StructMAn can also process whole proteins given by a file in fasta-format.**

## Step 2: Running StructMAn

StructMAn is a fully automated pipeline. Only one command is needed in order to process one input dataset:

     ./structman.py
or, if the input file is not inside the [designated input folder](https://github.com/kalininalab/d-StructMan/wiki/Input-and-Output-folder):

     ./structman.py -i [path to the input file]

If you want to perform a simple run that would take only one line of a .smlf-file as input, there is no need for creating a separate input file. Instead of giving a path to an input file, simply give the input with the '-i' flag:

     ./structman.py -i Q9Q288

StructMAn by default does not print anything to stdout. There are multiple levels of verbosity available by adding `--verbosity <1-4>` to the command. 
 
## Step 3: Enjoying the Results

The results are written into the [designated output folder](https://github.com/kalininalab/d-StructMan/wiki/Input-and-Output-folder).
There are two default output files:
1. the [classification table](https://github.com/kalininalab/d-StructMan/wiki/Classification-table) 
2. the [statistics file](https://github.com/kalininalab/d-StructMan/wiki/Statistics-file)
3. the [feature table](https://github.com/kalininalab/d-StructMan/wiki/Feature-Table)

## Step 4: Advanced usage

### Database mode  
**StructMAn is able to maintain once processed results in a local database**. More info about this feature can be found [here](https://github.com/kalininalab/d-StructMan/wiki/Database-mode)

### Deploying local resources
Most results provided by StructMAn are derived from structural information gained from the [PDB](https://www.rcsb.org/). Hence a local instance of it can significantly reduce the computation times of StructMAn. [Here](https://github.com/kalininalab/d-StructMan/wiki/Local-resources) is explained how to create local resources.
