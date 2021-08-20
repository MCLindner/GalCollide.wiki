## Differences in Circular Velocity
Significant differences were found between GalCollide and Identikit simulations of The Mice, despite the orbital parameters used being nearly identical (see our [paper](https://github.com/MCLindner/GalCollide/blob/master/Journal_Paper.pdf) documenting these differences). To explain this, we are exploring the differences in galaxy models used in the construction of our initial conditions.

A plot representative of the circular velocities as a function of radius for each component present in the galaxy models used with the Identikit software pacakge was created:

![Plots](https://github.com/MCLindner/GalCollide/blob/master/Images/CircularVelIDK.png)

This plot serves as a reproduction of one given in [Barnes and Hibbard (2008)](https://arxiv.org/pdf/0811.3039.pdf).
The spherical components, the bulge and halo, were created though interpolation of numerical profile files given [here](https://github.com/privong/IdentikitModels), and accounting for Plummer softening. The disk component was determined by subtracting the numerical components from a spherical approximation of the total galaxy model, as described in appendix A of Barnes and Hibbard (2008).
The axes are scaled from simulation units to physical units with velocity and length scale factors that were used for The Mice galaxies in [Privon (2013)](https://arxiv.org/pdf/1305.5865.pdf). The goal behind this reproduction was to create circular velocity plots for this model in physical units to explain discrepancies between Identikit simulations of The Mice and those conducted with GalCollide. 

Total circular velocity profile for GalCollide galaxy model, created with GalactICs (see [documentation](https://github.com/MCLindner/GalCollide/wiki/Creating-Galaxy-Models-with-GalactICS)):

![VCIRC](https://github.com/MCLindner/GalCollide/blob/master/Images/V_circ.png)

As we can see, although the maximum velocity is of the same order of magnitude as the that of the Identkit model, this galaxy model has a much more centrally concentrated circular velocity distribution. The circular velocity of this model also does not go to zero at zero radius.
As the velocity profiles are found to be notably different, this could explain the differences in behavior between Identikit and GalCollide simulations. Note that the effects of Plummer softening should be too small to make a significant difference in velocity the velocity dispersion of the final snapshots. 

## Next Steps
Going forward, a new galaxy model will be created to closer match that used in Identikit. We seek to create a model that goes to zero at zero radius, and tapers off similarly to the Identikit model. To do so, a program will be written to use Markov Chain Monte Carlo methods to optimize iteratively constructed galaxy models created using GalactICs, stopping when we converge on a model similar to what we desire. This model will still contain 84% dark matter, which is one notable difference from the Identikit model that will be preserved. Parameters that will be varied include the ratios of each components, truncation radii, inner cusp slopes, and more. Parameters that will be optimize include the radius and amplitude of the maximum circular velocity, the circular velocity at the edge of the galaxy model (approximately 20 kpc), and the circular velocity at zero radius. We also seek to maintain reasonable softening. 
