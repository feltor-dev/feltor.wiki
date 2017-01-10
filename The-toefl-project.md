## short description

## Equations 

## structure of input file
File format json

|Name | Type | Example value | Description |
|---| --- | --- | --- |
|n      | integer | 3 | # x-y-polynomials
|Nx     | integer |100| # grid points in x
|Ny     | integer |100| # grid points in y
|dt     | integer |3.0| time step in units of c_s/rho_s
|n_out  | integer |3  | # x-y polynomials in output
|Nx_out | integer |100| # grid points in x in output fields
|Ny_out | integer |100| # grid points in y in output fields
|itstp  | integer |2  |    steps between outputs
|maxout | integer |100|       # outputs excluding first
|eps_pol   | float |1e-6    |  accuracy of polarisation solver
|eps_gamma | float |1e-7    |  accuracy of Gamma 
|eps_time  | float |1e-10   |  accuracy of implicit time-stepper
|curvature  | float |0.00015|  magnetic curvature
|tau        | float |1      |  Ti/Te (only in gyrofluid models)
|nu_perp    | float |5e-3   |  pependicular viscosity
|amplitude  | float |1.0    |  amplitude of the blob
|sigma      | float |10     |  blob variance in units of rho_s
|posX       | float |0.3    |  blob x-position in units of lx
|posY       | float |0.5    |  blob y-position in units of ly
|lx         | float |200    |  lx in units of rho_s
|ly         | float |200    |  ly in units of rho_s
|bc_x   | char | "DIR"      |  boundary condition in x (one of PER, DIR, NEU, DIR_NEU or NEU_DIR)
|bc_y   | char | "PER"      |  boundary condition in y (one of PER, DIR, NEU, DIR_NEU or NEU_DIR)
|equations  | char | "global" |local, global, gravity_local, gravity_global
|boussinesq | bool | false    |boussinesq approximation in global models true or false
|friction   | float | 0     | friction coefficient in gravity model




## structure of output file

## links to publications
