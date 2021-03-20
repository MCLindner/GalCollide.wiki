GalCollide is designed to place tipsy snapshots of galaxy models into an initial condition for a collision. One way to build these models is with GalactICS. GalactICS creates self-consistent galaxy models and allows the user to define their own based on a number of physical parameters.

## Using a pre-made model

Navigate to the ./models directory and then to the model of your choice.

run \
**make model**

then \
**make galaxy**

In order to output model in tipsy format set **OutputTipsyFile=1** in the GalaxyModel file. The output file will be called rvtipsy.00000. Any of these models that do not have a black hole component (at least for now) can be used in GalCollide.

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

The specified .param files must be added to the Usermodel directory. Generally it is easiest to copy them from pre-made galaxy models and change them to your specifications. For example, the amount of dark matter found in the halo is proportional to the scale velocity parameter vh found in Halo.param.

As before, to build the galaxy run \
**make model**

then \
**make galaxy**

If you need to make changes to your model, run **make clean** and build the galaxy again. Again, in order to output model in tipsy format set OutputTipsyFile=1 in GalaxyModel file.

## Example: Creating an initial condition with a gas halo

