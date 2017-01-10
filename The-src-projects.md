Every project in the src folder typically consists of six files: 
- a Makefile
- a parameters.h file: this file contains a C-like struct of project parameters that are mapped to the input file
- a *.cuh file: this file contains the actual equations that are solved
- a *.cu file: this file executes on a workstation on the GPU or OpenMP and directly draws the results on screen
- a *_hpc.cu file: this program executes on a workstation on the GPU or OpenMP and writes the results to disk
- a *_mpi.cu file: this program executes on a cluster and writes the results to disk

The structure of the *.cu files typically consists of:
- setup of the hardware architecture
- reading the input file
- initialization of the fields and setup of solvers
- the main timeloop consisting of advancing the timestepper and writing output to disk/visualizing results
The programs also typically write to std::cout, which can be redirected to a file during execution