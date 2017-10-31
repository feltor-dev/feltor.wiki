This Wiki contains additional information about the FELTOR project including contribution guidelines and a Trouble-Shooting page. 

## What is FELTOR ?

FELTOR (Full-F ELectromagnetic code in TORoidal geometry) is a scientific software package that
 - contains a core-library (the dG library from discontinuous Galerkin) of optimized (mostly linear algebra) numerical 
algorithms and functions targeted at the simulation of two- and three-dimensional fluid equations (magenta region)
 - contains a collection of actual simulation projects and diagnostic programs of physical equations (blue region)

![structure](https://github.com/feltor-dev/feltor/wiki/FELTOR_table.jpg) 
The graph visualizes that the project is further devided into modules that are based on top of each other. 
This means that e.g. the topology level 3 makes use of the interface provided by the basic numerical algorithms (2)
and the vector and matrix operations (1), but not the Advanced numerical schemes (4).

## Features
 - FELTOR is free software
 - executes in parallel on a multitude of hardware architectures from single core CPU to hybrid MPI + OpenMP/GPU 
 - modular software design implementing the so-called 'container-free numerical algorithms' (s.a. [Design](Design))
 - we aim for the [FAIR](https://doi.org/10.1038/sdata.2016.18) (findable, accessible, interoperable, reusable) guiding principles of scientific data management 


## What FELTOR is not or cannot
 - discretize equations on unstructured grids 
 - a particle in cell (PIC) code 
 - discretize more than three spatial dimensions (no kinetic code)

## Reliability, Credibility, Speed

Reliability and Credibility are two important concepts for a scientific software package such as FELTOR. We cannot guarantee the software to be free of bugs. In order to be as correct as possible we employ "unit-testing". Unit-testing means that every class and function we write is tested in at least one test program. This amounts to a plethora of tests for everything we publish. The test programs are designed to e.g. test convergence of algorithms or check the validity of output under different circumstances. 
Moreover, we also write benchmark programs for performance critical functions (which means nearly all of them) to guarantee that we can achieve speed on every hardware that we support. 
 
