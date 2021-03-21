GalCollide combines galaxy models to create an initial condition for a collision. Two given galaxy models are placed in a Keplerian orbit defined by various orbital parameters, and combined into a tipsy snapshot. This snapshot can then be integrated using ChaNGa.

GalCollide currently supports stars, dark matter, and gas. If the initial conditions do contain gas, GalCollide will automatically account for it. Note that gas is not scale free.

GalCollide also includes a tool for transforming a tipsy snapshot into observation coordinates by transforming them by the typical _Euler angles_. Additionally, GalCollide includes a tool for creating animated .gif files from the .ppm files output by ChaNGa.


## Running GalCollide
Simply place the desired galaxy models in InitialConditions directory and specify their file names in _**Parameters.py**_. The output file name is specified along with orbital parameters in _**Parameters.py**_. Next, run _**GalCollide.py**_ to create the initial condition snapshot and other output files. Upon completion, GalCollide displays a plot of the solution to the two body problem for the IC.

### Example _**Parameters.py**_ file:
<pre>
#!/usr/bin/env python

import pynbody

# Paths to tipsy files for galaxy models
Gal1 = pynbody.load('./InitialConditions/initMW')
Gal2 = pynbody.load('./InitialConditions/initMW2')

# dDelta for changa param file
dDelta = .01

# Perigalactic distance in kpc
d_perigalactic = 14.8

# Initial separation distance in kpc
initial_separation = 10**2

# Eccentricity of system
eccentricity = 0.99

# Time in Myr since first perigalacticon passage of desired output snapshot
time = 250

# Dynamical mass of the system in kg
mDyn =  1.312687200755e+42

# Output file name
writename = "TheMice.tipsy"

# Euler angles to transform each galaxy by
Omega1, w1, i1 = 0, 4.10152, 0.261799
Omega2, w2, i2 = 0, 3.49066, 0.436332

# Transform galaxies by Euler angles
transform = True
</pre>

### Parameter definitions:
The galaxies are placed in an orbit defined by the perigalactic distance of the system, their initial separation, the eccentricity of the system, and the masses of the galaxies. 

The final tipsy snapshot that is output is at the specified time since first perigalacticon passage.

The mass, velocity, and temperature of each particle is scaled to meet the desired dynamical mass.

The rotation matrix for transforming each galaxy by the defined Euler angles is defined as follows:
<pre>
c_a = np.cos(a)
c_b = np.cos(b)
c_g = np.cos(g)

s_a = np.sin(a)
s_b = np.sin(b)
s_g = np.sin(g)

amat = np.matrix([[c_a,  s_a,  0.0],
                  [-s_a, c_a,  0.0],
                  [0.0,  0.0,  1.0]])

bmat = np.matrix([[1.0,  0.0,  0.0],
                  [0.0,  c_b,  s_b],
                  [0.0, -s_b,  c_b]])

gmat = np.matrix([[c_g,  s_g,  0.0],
                  [-s_g, c_g,  0.0],
                  [0.0,  0.0,  1.0]])

tmp1 = np.matmul(amat, bmat)
rmat = np.matmul(tmp1, gmat)
</pre>

with a = Omega, b = i, and g = w. The rotation matrix is then applied on each particle in the system.

### Outputs:
* _**writename.tipsy**_ \
This is the tipsy snapshot of the interacting galaxies.

* _**writename.tipsy.param**_ \
This file contains integration parameters for ChaNGa. See ChaNGa documentation for more information. 

* _**writename.tipsy.director**_ \
The director file allows ChaNGa to output a "movie" of the interacting galaxies. See ChaNGa documentation for more information. 

* _**writename.tipsy.info**_ \
The info file contains useful things such as the dynamical mass of the system.

Copy outputs (writename*) to your ChaNGa working directory and run your simulation! The final tipsy snapshot that is output is at the time since first perigalacticon passage specified in the Parameters.py file.

## Using CHaNGa to integrate GalCollide outputs
### Running ChaNGa
To run ChaNGa on your local machine, run 

**./charmrun +p 4 ./ChaNGa writename.param**

ChaNGa will output tipsy snapshots and a variety of log files. If the director is included, as it is specified by default to be in the .param, ChaNGa will also output a "movie" in the form of .ppm files.

### Running ChaNGa in parallel. (MOX HYAK)
See ChaNGa documentation for machine specific build instructions. \
To use ChaNGa in parallel, run 

**module load gcc_4.8.5-impi_2017** \
**mpirun ./ChaNGa writename.param** 

Once finished, you can place the ChaNGa output files into the data directory and run _**MakeMovie.py**_ to create a .gif of the interaction, which will be saved in the Animations directory.

## Transforming to observation frame:
Move your ChaNGa outputs to the Data directory (or wherever, just specify the path in _**ObservationParameters.py**_). To transform a tipsy snapshot 
(_**writename.tipsy**_) into the observation frame of reference, specify viewing angles in _**ObservationParameters.py**_. These viewing angles are the typical Euler angles relative to the orbital frame, and are defined as follows:

<pre>
xmat = np.matrix([[1.0,  0.0,  0.0],
                  [0.0,  c_x,  s_x],
                  [0.0, -s_x,  c_x]])

ymat = np.matrix([[c_y,  0.0, -s_y],
                  [0.0,  1.0,  0.0],
                  [s_y,  0.0,  c_y]])

zmat = np.matrix([[c_z,  s_z,  0.0],
                  [-s_z, c_z,  0.0],
                  [0.0,  0.0,  1.0]])

tmp1 = np.matmul(xmat, ymat)
rmat = np.matmul(zmat, tmp1)
</pre>

The (x, y, z) and (vx, vy, vz) of each particle are then transformed by the rotation matrix rmat.

Example _**ObservationParameters.py**_ file:

<pre>
#!/usr/bin/env python

import pynbody

# Tipsy snapshot to transform into observation frame
snapshot = pynbody.load('./Data/TheMice.tipsy.005000')

# Viewing angle relative to orbital plane
w = 1.36136
i = -0.767945
Omega = -2.26893
</pre>

Next, run _**ObservationFrame.py**_, which will output the final product, scaled.tipsy.
