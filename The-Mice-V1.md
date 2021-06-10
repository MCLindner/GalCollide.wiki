# Recreating The Mice
A self consistent simulation of The Mice, NGC 4676, was conducted by Privon et al. in _Dynamical Modeling of Galaxy Mergers Using Identikit (2013)._   Identikit uses a combination of N-Body and particle simulations to enable rapid exploration of the parameter space of galaxy mergers. The goal of this experiment is to recreate these results using the GalCollide interaction code to set up the initial condition for completely self-consistent N-Body simulation. Our first step was to place two milky way galaxies on a collision course that matches that of the mice. We then switched to a 84% dark matter cosmology and did the same thing, this time including gas in the simulation. Once that was seen to function properly, we attempted to recreate The Mice more closely by scaling our galaxy models to match the dynamical mass used in Privon et al.

Orbital parameters and viewing angles are specified in this study as:
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/Chart)

Position and velocity space representations of the Privon et al. Identikit simulation of the mice:
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/Plots)

## First Attempt - Stars and Dark Matter Only
### Setup
Note - this portion of the experiment was conducted before mass scaling was introduced to GalCollide. Because of this, a length and velocity scaling factor were used when transforming to the observation frame. If the total mass is scaled to match that of the models used in Privon et al., this should not be needed.

The GalCollide initial condition was created using a simple Milky Way model for both galaxies. This model is the default "MW" model that is included with GalactICS, and is composed of a Sersic bulge, exponential disk, and a cuspy halo. This model can also be found in the GalCollide initial conditions directory.

The parameters given by Privon et. al. were copied into GalCollide's Parameters.py file:
<pre>
#!/usr/bin/env python

import pynbody

# Paths to tipsy files for galaxy models
Gal1 = pynbody.load('./InitialConditions/GasHaloICV3')
Gal2 = pynbody.load('./InitialConditions/GasHaloICV3')

# dDelta for changa param file
dDelta = .01

# Perigalactic distance in kpc
d_perigalactic = 14.8

# Initial separation distance in kpc
initial_separation = 10**2

# Eccentricity of system
eccentricity = 0.99

# Time in Myr since first perigalacticon passage of desired output snapshot
time = 175

# Output file name
writename = "MiceGasHaloV3"

# Euler angles to transform each galaxy by
W1, w1, i1 = 0, 4.10152, 0.261799
W2, w2, i2 = 0, 3.49066, 0.436332

# Transform galaxies by Euler angles
transform = True
</pre>

The output from GalCollide was then integrated using ChaNGa. The tipsy snapshot output from ChaNGa was then transformed to the observation frame with viewing angles specified in the ObservationParameters.py file:
<pre>
#!/usr/bin/env python

import pynbody

# Tipsy snapshot to transform into observation frame
snapshot = pynbody.load('./Data/TheMiceV3.tipsy.002601')

# Length scale factor
L = 39.5

# Velocity scale factor
V = 165

# Viewing angle relative to orbital plane
thetax = 1.36136
thetay = -0.767945
thetaz = -2.26893
</pre>

### Results
An attempt was made to recreate the position and velocity space plots from Privon et al.:
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/PosVelDiagram.png)

There does seem to be some discrepancy between the GalCollide and Identikit. Refinement of the galaxy models used in the initial condition is likely required. Our model was far lighter than you would expect of a typical Milky-Way type galaxy, and contains a higher mass fraction of dark matter than the Privon et al. model.

Our simulation does however match the spiral characteristics of observational images of The Mice. Pictured is an image of our simulation created using ChaNGa's movie functionality:

![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/TheMiceV3Flipped.png)

As compared to a Hubble Image of The Mice:

![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/TheMice.jpg)

This seems promising for GalCollides ability to set up initial conditions for self-consistent N-Body simulation of interacting galaxies.

Going forward, this simulation will be repeated using a model with a gas halo and a lower mass fraction of dark matter.

## Adding in Gas
### Setup
A galaxy model was created consisting of a Sersic bulge, an exponential stellar disk, a cuspy dark matter halo, and a gas halo. This model was composed of 84% dark matter, as described in the GalactICs section of this wiki. This model was used as both galaxy models within GalCollide to setup a collision to reattempt a recreation of The Mice. The exact same param and director files were used in this simulation.

### Results
Again, we try to recreate the position and velocity space plots from Privon et al.:
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/MiceGasPV.png)

It is clear that this is not much of an improvement. However, it does provide us an interesting look into the behavior of gas in our simulations. Note that the following plots are not in the observation frame. We can watch as the gas heats as the galaxies collide.

Shown here is a histogram of the temperature density of the system over the course of the simulation:
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/TempDensity.png)

## Scaling the Mass
### Setup
As we have seen, our new galaxy model doesn't make our results any more similar to Privon et al. A new line of thinking is to scale the dynamical mass to match that used in their simulation. Doing so eliminates the need for length and velocity scaling factors. This portion of the experiment was conducted with the updated version of GalCollide, and requires an updated parameter file:
<pre>
#!/usr/bin/env python

import pynbody

# Paths to tipsy files for galaxy models
Gal1 = pynbody.load('./InitialConditions/GasHaloICV4')
Gal2 = pynbody.load('./InitialConditions/GasHaloICV4')

# dDelta for changa param file
dDelta = .01

# Perigalactic distance in kpc
d_perigalactic = 14.8

# Initial separation distance in kpc
initial_separation = 200

# Eccentricity of system
eccentricity = 0.99

# Time in Myr since first perigalacticon passage of desired output snapshot
time = 175

# Dynamical mass of the system in kg
mDyn = 1.312687200755e+42

# Output file name
writename = "MiceScaledMassV3"

# Euler angles to transform each galaxy by
W1, w1, i1 = 0, 4.10152, 0.261799
W2, w2, i2 = 0, 3.49066, 0.436332

# Transform galaxies by Euler angles
transform = True
</pre>

The two body problem using the scaled models is as follows:
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/TwoBodyXY_img.png)
