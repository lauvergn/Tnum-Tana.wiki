# Introduction

TNUM and TANA are two components of a Fortran library or code that deal with Kinetic Energy Operators (KEO), $T$, in curvilinear coordinates, $Q$, for molecular systems.
Furthermore, the library can compute the Cartesian coordinates, $X$, from the curvilinear ones (or the reverse). 

* TANA computes $T$ analytically or the metric tensor. It is restricted to polyspherical coordinate types.
* TNUM computes $T$, or more precisely, the metric tensor numerically but exactly using automatic differentiation techniques. In terms of curvilinear coordinates, TNUM can handle complicated curvilinear coordinates by adding coordinate transformations to the polyspherical or z-matrix coordinates. 

Both codes share many functionalities, in particular for the input data file, and TNUM is used to check the exactness of TANA KEO.

 
