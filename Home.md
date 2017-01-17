This Wiki is the user-oriented documentation of the feltor library.

## What is FELTOR ?
![3dsimulation](3dpic.jpg)
FELTOR is a scientific software package that can be used to discretize and solve (gyro-)fluid equations in space and time. It contains a core-library (the dg library from Discontinuous Galerkin) of optimized (mostly linear algebra) numerical algorithms and functions as well as a collection of actual simulation projects and diagnostic programs of physical equations. 

## Features
 - executes in parallel on a multitude of hardware architectures from single core CPU to hybrid MPI + OpenMP/GPU 
 - includes HECTOR, a powerful high precision structured grid generator
 - modular software design implementing the so-called 'container-free numerical algorithms'
 - we  aim for the [FAIR](https://doi.org/10.1038/sdata.2016.18) (findable, accessible, interoperable, reusable) guiding principles of scientific data management 
 - FELTOR is free software

## What FELTOR is not or cannot
 - discretize equations on unstructured grids 
 - a particle in cell (PIC) code 
 