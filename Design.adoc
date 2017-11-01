The dG library is built on compile-time polymorphism, i.e. templates. The template parameter is the machine you want to run the code on ( actually the container and matrix class in the code) . 
The design pattern is called **"container free numerical algorithms"**. 
### Advantages
* Numerical algorithms can be formulated in the code without specifying the machine  
* All advantages of polymorphism in general ( increased code readability, less code, less error prone, ... )
* With the help of include guards our code compiles on machines without MPI, GPUs or nvcc available. (This wouldn't be possible with runtime polymorphism)

### Drawbacks
* Each time the machine is changed the code ultimately has to be recompiled 
* Compilation takes a long time (but not prohibitively long)
* The set of primitive functions provided restricts the number of possible numerical algorithms ( e.g. direct solvers cannot be implemented with this library)
* The use of primitive functions limits the optimization possibilities to the scope of each of the functions. 
