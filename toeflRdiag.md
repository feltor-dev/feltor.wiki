This program is the diagnostic program for the [toefl project](The-toefl-project)
## Input file
A valid netcdf-4 file containing 

| name | type | Dimensionality | description |
| ---  | ---  | --- |----------- |
| inputfile | text attribute | 1 | a json string containing parameters as described in the [toefl project](The-toefl-project)
| electrons | Dataset | 3 |  The electron density (time, y, x)
| ions      | Dataset | 3 | The ion density (time, y,x)
| potential | Dataset | 3 | The electric potential (time, y, x)

Any file satisfying these prerequisites will produce valid output. 
## Output file 
File format: netcdf-4/hdf5

| name | type | description |
| ---  | ---  | ----------- |
| inputfile | text attribute | copy of inputfile attribute of the input file (the json string of the simulation input file)
| time | Dataset | the time steps at which variables are written
| posX | Dataset | centre of mass (COM) position x-coordinate (time)
| posY | Dataset | COM y-position (time)
| velX | Dataset | COM x-velocity (time)
| velY | Dataset | COM y-velocity (time)
| accX | Dataset | COM x-acceleration (time)
| accY | Dataset | COM y-acceleration (time)
| velCOM | Dataset |absolute value of the COM velocity (time)
| posXmax| Dataset |maximum amplitude x-position (time)
| posYmax| Dataset |maximum amplitude y-position (time)
|velXmax| Dataset |maximum amplitude x-velocity (time)
|velYmax| Dataset |maximum amplitude y-velocity (time)
|maxamp |Dataset |value of the maximum amplitude (time) 
|compactness_ne| Dataset |compactness of the density field (time)
|Ue| Dataset| entropy electrons (time)
| Ui |Dataset| entropy ions (time)
| Uphi| Dataset|  exb energy (time)
| mass| Dataset | mass of the blob without background (time)
