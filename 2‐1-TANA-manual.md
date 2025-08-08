# Introduction

TANA enables to obtain the analytical expression of a KEO for a molecular system describes by polyspherical coordinates.

There are no limitations in terms of the size of the molecular system, although the computational resources might be an issue.

For instance, it takes less than a minute to compute the KEO of the Eigen cation (33 coordinates). In the MCTDH operator format, the KEO has about 4000 terms.

For $`N_2-He`$, the TANA KEO in the MCTDH format is:

```text
--------------------------------------------------
 modes   | R1-F(BF) | R2-F(BF) | theta2-F(BF)
----------------------------------------------------

-3.9175677360407236d-005 |1   q^-2 |3   sin^-1*dq*sin*dq
-3.9175677360407236d-005 |1   dq^2
-7.8321809119980541d-005 |2   q^-2 |3   sin^-1*dq*sin*dq
-7.8321809119980541d-005 |2   dq^2

```
The input file can be downloaded here: [[https://github.com/lauvergn/Tnum-Tana/blob/main/DOC/data/dat_jacobiN2-He|dat_jacobiN2-He]]

For 
a given molecular system composed of $`N_{at}`$ atoms, two steps are required to define the polyspherical coordinates:
1. Definition of the bunch of the $`(N_{at}-1)`$ internal vectors (without the one between the laboratory frame origin and the molecule center-of-mass)
2. The definition of the sub-systems or local frames attached to the vectors. 

Then, the vector coordinates are defined as spherical coordinates (with subtleties for vectors involved in a frame definition) or Cartesian coordinates.
