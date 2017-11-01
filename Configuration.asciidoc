The Makefiles in FELTOR are configured by hardware specific *.mk files in the config folder. Every Makefile includes
these files in the order  

    `feltor/config/default.mk`  
    `feltor/config/*.mk`    
    `feltor/config/devices/devices.mk`     

The machine specific config files should have an include guard and can overwrite one of the following variables:

|parameter | default | description |
|--- | ---| ---|
| INCLUDE  | -I$(HOME)/include | cusp, thrust, json and the draw libraries. The default value (and also all cluster Makefiles) expects to find (symbolic links to ) these libraries in your home folder |
| CC | g++ | C++ compiler
| MPICC | mpic++  | mpi compiler
| OPT | -O3 | optimization flag
| NVCCARCH | -arch sm_20 | nvcc gpu compute capability
| OMPFLAG | -fopenmp |openmp flag for CC and MPICC
| LIBS | -lnetcdf -lhdf5 -lhdf5_hl | netcdf library for file output
| JSONLIB | -L$(HOME)/include/json/../../src/lib_json -ljsoncpp | linker to the json library 
| GLFLAGS  | $$(pkg-config --static --libs glfw3) | glfw3 installation (if glfw3 was installed correctly this should work) |

The file `feltor/config/devices/devices.mk` defines device specific configurations and MACROS that essentially steer the behaviour of the cusp and thrust libraries and serve as include guards. These are activated by setting the variable **device**, which for now can take three different values:

| value | description| flags |
| --- |--- | --- |
| gpu | takes nvcc for the gpu specific code |  -DCUSP_DEVICE_BLAS_SYSTEM=CUSP_DEVICE_BLAS_CUBLAS -lcublas -DCUSP_USE_TEXTURE_MEMORY -D_FORCE_INLINES -DTHRUST_DEVICE_SYSTEM=THRUST_DEVICE_SYSTEM_CUDA  |
| omp | redirects device calls to OpenMP | -DTHRUST_DEVICE_SYSTEM=THRUST_DEVICE_SYSTEM_OMP |
| mic | specific Intel Xeon Phi architecture | -DTHRUST_DEVICE_SYSTEM=THRUST_DEVICE_SYSTEM_OMP |

The **device** variable can be set inside a Makefile or on the command line e.g. 

`make feltor device=omp`

The last place to configure the behaviour of the library is the file 

`feltor/inc/dg/backend/typedefs.cuh`

where useful typedefs are defined. 