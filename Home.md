This Wiki is the **user-oriented** documentation of the feltor library and specifically contains the documentation of actual physical projects and diagnostics. For the developper oriented documentation containing our documentation of library functions [see here](http://feltor-dev.github.io/feltor/inc/dg/html/modules.html)

## What is FELTOR ?

FELTOR (Full-F ELectromagnetic code in TORoidal geometry) is a scientific software package that
 - contains a core-library (the dG library from discontinuous Galerkin) of optimized (mostly linear algebra) numerical 
algorithms and functions 
 - which can be used as a standalone library to discretize and solve two- and three-dimensional (gyro-)fluid equations in space and time
 - includes HECTOR, a powerful high precision structured grid generator
 - contains a collection of actual simulation projects and diagnostic programs of physical equations

![3d plot of parallel velocity](https://github.com/feltor-dev/feltor/wiki/3dpic.jpg)
## Features
 - FELTOR is free software
 - executes in parallel on a multitude of hardware architectures from single core CPU to hybrid MPI + OpenMP/GPU 
 - modular software design implementing the so-called 'container-free numerical algorithms'
 - we  aim for the [FAIR](https://doi.org/10.1038/sdata.2016.18) (findable, accessible, interoperable, reusable) guiding principles of scientific data management 


## What FELTOR is not or cannot
 - discretize equations on unstructured grids 
 - a particle in cell (PIC) code 
 
