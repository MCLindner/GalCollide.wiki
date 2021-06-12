## Circular Velocity
Significant differences were found between GalCollide and Identikit simulations of The Mice. To explain this, we are exploring the differences in galaxy models used.

Velocity profiles for Identikit galaxy model (disk component in progress):
![IdentikitModels](https://github.com/MCLindner/GalCollide/blob/master/Images/IdentikitModels.png)

Circular velocity was calculated for each component using provided models [here](https://github.com/privong/IdentikitModels), and accounting for Plummer softening. Length and mass scaling factors given in the Identikit simulation of The Mice were used to move from simulation units to physical units.

Total velocity profile for GalCollide galaxy model, created with GalactICs (see [documentation](https://github.com/MCLindner/GalCollide/wiki/Creating-Galaxy-Models-with-GalactICS)):

![VCIRC](https://github.com/MCLindner/GalCollide/blob/master/Images/V_circ.png)

We see that the maximum velocity is of the same order of magnitude as the that of the Identkit model.

If the velocity profiles are found to be notably different, this could explain the differences in velocity dispersion between Identikit and GalCollide simulations. The effects of Plummer softening should be too small to make a significant difference in velocity the velocity dispersion of the final snapshots. 

## Density Profiles