## Step 1: Input preparation
The standard input format of structman is called [simple mutation list format (.smlf)](https://github.com/sanjaysrikakulam/structman/wiki/Simple-Mutation-List-Format-(.smlf)). It is a tab or space separated text file format containing the proteomic positions to be mapped and analyzed by structman.

A simple example would be:

    P03023	T329P		other
    TP03023	T329H		damaging
    P03023	T329E		damaging
    P03023	T329Q		damaging
    P03023	T329K		damaging
    P03023	T329R		other
    Q9Q288	P1L		other
    Q9Q288	P1H		other
    Q9Q288	Q2E		other
    Q9Q288	I3L		other
    Q9Q288	I3N		other
    Q9Q288	I3S		damaging

## Step 2: Running StructMAn

StructMAn is a fully automated algorithmic pipeline. Only one command is needed in order to process one input dataset:

     ./structman.py
or, if the input file is not inside the [designated input folder](https://github.com/sanjaysrikakulam/structman/wiki/Input-and-Output-folder):

     ./structman.py -i [path to the input file]

## Step 3: Enjoying the Results

The results are written into the [designated output folder](https://github.com/sanjaysrikakulam/structman/wiki/Input-and-Output-folder).
There are two default output files:
1. the [classification table](https://github.com/sanjaysrikakulam/structman/wiki/Classification-table) 
2. the [statistics file](https://github.com/sanjaysrikakulam/structman/wiki/Statistics-file)