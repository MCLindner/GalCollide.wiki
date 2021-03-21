GalCollide is designed to place tipsy snapshots of galaxy models into an initial condition for a collision. One way to build these models is with GalactICS. GalactICS creates self-consistent galaxy models and allows the user to define their own based on a number of physical parameters.

## Using a pre-made model

Navigate to the ./models directory and then to the model of your choice.

run \
**make model**

then \
**make galaxy**

In order to output model in tipsy format set **OutputTipsyFile=1** in the _GalaxyModel_ file. The output file will be called _rvtipsy.00000_. Any of these models that do not have a black hole component (at least for now) can be used in GalCollide.

## Creating a custom galaxy model
Navigate to the ./models/Usermodel folder. 
The Galaxy Model file contains list of parameter files for different components. For example,
<pre>                      
#List of Parameter Files for components
Component=GasDisk.param
Component=StellarDisk.param
Component=Bulge.param
Component=GasHalo.param
Component=Halo.param
Component=Blackhole.param
Units=Units.param
</pre>

The specified .param files must be added to the Usermodel directory. Generally it is easiest to copy them from pre-made galaxy models and change them to your specifications. For example, the amount of dark matter found in the halo is proportional to the scale velocity parameter vh found in _Halo.param_.

As before, to build the galaxy run \
**make model**

then \
**make galaxy**

If you need to make changes to your model, run **make clean** and build the galaxy again. Again, in order to output model in tipsy format set OutputTipsyFile=1 in the _GalaxyModel_ file.

## Example: Creating an initial condition with a gas halo
The goal of this example is to create a galaxy model with a gaseous halo. We want this model to follow typically cosmologies, containing 84% dark matter. We start by copying all the files from the pre-made M31c_gashalo model directory to a Usermodel directory. It is useful to first generate the model, and load the snapshot into a Jupyter notebook using Pynbody in order to find the relative fraction of baryons to dark matter. From there, we can adjust them to the ratio we desire. This process, however, can be cumbersome and somewhat unintuitive. 

The important files to look at during this process are _Halo.param_ and _GasHalo.param_. Specifically, in _Halo.param_, we want to look at the scale velocity, and in _Gashalo.param_ we want to look at the central density and sound speed parameters.

The total mass of dark matter is proportional to the scale velocity. The total mass of gas is a little more complicated, as it depends both on the sound speed and central density. 

None of these quantities are independent of one another, and there seem to be some strange behavior with the sound speed in particular, but in general the masses of dark matter and gas very as described. Below are plots of the relationships found during the generation of this example model:
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/CentralDensityvMass.png)
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/SoundSpeedvMass.png)

Regardless of any strange behavior, the generated models should be stable over time, and as long as you reach the mass ratios you desire, everything should work well. After much tweaking, we were able to successfully generate a model with 84% dark matter using the following parameter files: 

* _GasHalo.param_:
<pre>
# Parameters for a gas halo
#
modeltype=GasHalo
# Central density
#rhogh0=.017
rhogh0 = .6123
#rhogh0 = .15
# Sound speed
#siggh=1.3
siggh=1.5
#siggh=2.1
#siggh=2.175
rtrunc=300.0
drtrunc=10.0
nobj=100000
stream=0.5
softening_radius=0.10
</pre>

* _Halo.param_:
<pre>
# Parameters for a Cuspy Halo
#
modeltype=CuspyHalo
# Scale radius
rh=6.07
# Scale velocity
#vh = 2.98
vh=3.086
#vh = 3.2
# alpha - inner cusp slope
alpha=1.0
# beta - outer cusp slope
beta=2.3
# truncation radius
rtrunc=300.
# truncation interval
drtrunc=50.0
# if epsilon < 0 - it will be set to radius[0] for the grid
epsilon=1.0e-3
#####
# This is the dark halo.  If you want it contracted by the baryonic
# components (disk+bulge) set this flag to 1. NOTE: the HaloContraction
# flag must be turned on in the Galaxy model metadata parameter file
######
#with_adiabatic_contraction=1
######
# Optionally turn on radial anisotropy for the dark halo
# NOTE: Halo equilibrium in the presence of a disk will not be exact
# but this is a useful starting point for setting up a spiral galaxy model
# with a radially anisotropic halo
#######
with_anisotropy=0
#r_anisotropy=200.0
###########################
## Only these parameters can be changed after a model has been built with dbh
## #########################
nobj=100000
stream=0.5
softening_radius=0.10
</pre>

## Units
Length and velocity units can be changed in _Units.param_, and default to G=1 simulation units.
An useful output to reference is _Model_Summary_.
<pre>
Galaxy Model generated on host michael-manjaro
----------

----------
Natural Units assuming G=1:
[Length]  : 1 kpc
[Time]    : 9.77792e+06 yr
[Velocity]: 100 km/s
[Mass]    : 2.32503e+09 solar masses
----------

Grid Parameters
----------
Radial range:     r0=1e-05 to r1=100000
Number of decades             : NDecades=10
Number of divisions per decade: NPerDecade=200
Number of radialbins          : NRadialBins=2000
----------

Components
----------
NComponents: 4
</pre>
