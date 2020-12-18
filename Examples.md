## Recreating The Mice
A self consistent simulation of The Mice was conducted by Privon et al. in _Dynamical Modeling of Galaxy Mergers Using Identikit (2013)._   Identikit uses a combination of N-Body and particle simulations to enable rapid exploration of the parameter space of galaxy mergers. The goal of this experiment is to recreate these results using the GalCollide interaction code to set up the initial condition for completely self-consistent N-Body simulation, and recreate the results from Privon et al.

Orbital parameters and viewing angles are specified by
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/Chart)

Position and velocity space representations of the Privon et al. Identikit simulation of the mice:
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/Plots)

### Setup
The GalCollide initial condition was created using a simple Milky Way model for both galaxies. This model is the default "MW" model that is included with GalactICS, and is composed of a Sersic bulge, exponential disk, and a cuspy halo.

### Results
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/PosVelDiagram.png)
There does seem to be some discrepancy between the GalCollide and Identikit. Refinement of the galaxy models used in the initial condition is likely required. Our model was far lighter than you would expect of a typical Milky-Way type galaxy, and contains a higher mass fraction of dark matter than the Privon et al. model.

Our simulation does however match the spiral characteristics of observational images of The Mice:
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/TheMiceV3Flipped.png)
![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/TheMice.jpg)

Going forward, a simulation will be conducted using a model with a gas halo and a lower mass fraction of dark matter.