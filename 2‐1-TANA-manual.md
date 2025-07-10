# Introduction

TANA enables to obtain the analytical expression of a KEO for a molecular system describes by polyspherical coordinates.

There are no limitations in terms of the size of the molecular system, although the computational resources might be an issue.

For instance, it takes less than a minute to compute the KEO of the Eigen cation (33 coordinates). In the MCTDH operator format, the KEO has about 4000 terms.

For $`N_2-He`$, the TANA KEO in the MCTDH format is:
> 

For a given molecular system composed of $`N_{at}`$ atoms, two steps are required to define the polyspherical coordinates:
1. Definition of the bunch of the $`(N_{at}-1)`$ internal vectors (without the one between the laboratory frame origin and the molecule center-of-mass)
2. The definition of the sub-systems or local frames attached to the vectors. 

Then, the vector coordinates are defined as spherical coordinates (with subtleties for vectors involved in a frame definition) or Cartesian coordinates.
