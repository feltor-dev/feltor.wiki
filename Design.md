The dG library is built on compile-time polymorphism, i.e. templates. Currently, there are two parameters: the machine you want to run the code on (container and matrix class in the code) and the geometry you want to use (e.g. orthogonal vs. curvilinear coordinates). 
The design pattern is called **"container free numerical algorithms"** and in extension **"geometry free numerical algorithms"**. 
### Advantages
* Numerical algorithms can be formulated in the code without specifying the machine or geometry 
* All advantages of polymorphism in general ( increased code readability, less code, less error prone, ... )
* With the help of include guards our code compiles on machines without MPI, GPUs or nvcc available. (This wouldn't be possible with runtime polymorphism)

### Drawbacks
* Each time the machine or the geometry is changed the code ultimately has to be recompiled 
* Compilation takes a long time
* The set of primitive functions provided restricts the number of possible numerical algorithms ( e.g. direct solvers cannot be implemented with this library)
