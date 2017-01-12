## short description

## equations 

## structure of input file
File format: json

|Name | Type | Example | Default | Description |
|---| --- | --- | --- | --- |
|n      | integer | 3 | - |# x-y-polynomials
|Nx     | integer |100| - |# grid points in x
|Ny     | integer |100| - |# grid points in y
|dt     | integer |3.0| - |time step in units of c_s/rho_s
|n_out  | integer |3  | - |# x-y polynomials in output
|Nx_out | integer |100| - |# grid points in x in output fields
|Ny_out | integer |100| - |# grid points in y in output fields
|itstp  | integer |2  | - |   steps between outputs
|maxout | integer |100| - |      # outputs excluding first
|eps_pol   | float |1e-6    | - |  accuracy of polarisation solver
|eps_gamma | float |1e-7    | - | accuracy of Gamma 
|eps_time  | float |1e-10   | - | accuracy of implicit time-stepper
|curvature  | float |0.0001| - | magnetic curvature
|tau        | float array | [-1.0, 1.0]      | - | T_s/(Z_s Te)
mu        |  float array | [-1.0, 1.0] | -  |  m_s/(Z_s m_e)
z           |  integer array | [-1,1] | - | charge number
|nu_perp    | float |5e-3   | - | pependicular viscosity
|amplitude  | float |1.0    | - | amplitude of the blob
|sigma      | float |10     | - | blob variance in units of rho_s
|posX       | float |0.3    | - | blob x-position in units of lx
|posY       | float |0.5    | - | blob y-position in units of ly
|lx         | float |200    | - | lx in units of rho_s
|ly         | float |200    | - | ly in units of rho_s
|bc_x   | char | "DIR"      | - | boundary condition in x (one of PER, DIR, NEU, DIR_NEU or NEU_DIR)
|bc_y   | char | "PER"      | - | boundary condition in y (one of PER, DIR, NEU, DIR_NEU or NEU_DIR)
|debye | float | 0| 0 | debye length parameter

The default value is taken if the value name is not found in the input file. If there is no default and 
the value is not found, 
the program exits with an error message. 




## structure of output file
File Format: netcdf-4 /hdf5

Name | Type | Dimensionality | Description 
---|---|---|---|
inputfile  |             text attribute | 1 | verbose input file as a string 
energy_time              | Dataset | 1 | timesteps at which 1d variables are written
time                     | Dataset | 1 | time at which fields are written
x                        | Dataset | 1 | x-coordinate 
y                        | Dataset | 1 | y-coordinate
electrons                | Dataset | 3 | electon density (time, y, x)
positrons                  | Dataset | 3 | positron density (time, y, x)
potential                | Dataset | 3 | electric potential (time, y, x)
vorticity                | Dataset | 3 | Laplacian of potential (time, y, x)
dEdt                     | Dataset | 1 | change of energy per time (energy_time)
dissipation              | Dataset | 1 | diffusion integrals (energy_time)
energy                   | Dataset | 1 | total energy integral (energy_time)
mass                     | Dataset | 1 | mass integral (energy_time) 


## links to publications
- A. Kendl, G. Danler, M. Wiesenberger, M. Held, "Interchange instability in matter-antimatter plasmas" (2017) https://arxiv.org/abs/1611.07836