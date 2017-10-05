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

## Terms of use
The MIT License gives you great freedom in what you do with the code. It basically allows you to do anything you like as long as you name us (Matthias Wiesenberger and Markus Held) as creators (s.a. [Contributions](Contributions) ), in particular in publications that use FELTOR to produce results. In this case we suggest to take a snapshot of the used code and create and cite a DOI via e.g. [Zenodo](http://www.zenodo.org) or to cite one of the existing DOIs if you did not alter the contained code in any way. We are happy if you cite our papers, but you don't have to just because you used our code and we certainly do not demand to be coauthors when we do not contribute directly to your results. 
 
