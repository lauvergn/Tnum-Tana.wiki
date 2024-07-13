# Manual of TNUM and TANA

## Introduction
TNUM is a Fortran 90 library which enables to calculate numerically and exactly kinetic energy operator (KEO), **T**, or the metric tensor (covariant, **g**, or contravariant, **G**, components) using several kinds of curvilinear coordinates for a molecular system of any size, without build in limitation.

It can deal with reduced dimensionality KEO (rigid or flexible constraints or other approximations).
With respect to similar approaches or codes, it is highly flexible in terms coordinates. One can add several coordinates transformations (no limitation) between the coordinates used for the dynamics (**Qdyn** or **Qact**) and the Cartesian coordinates (body-fixed).
The exactness is guaranteed by the automatic differentiation procedures used for all coordinate transformations (except one or two).


TANA is a Fortran 90 library which generates analytical KEO for polyspherical coordinates (with ou without sub-systems). With TNUM, It shares the same input file.

## Kinetic Energy Operator with curvilinear coordinates

The molecular system has $Nat$ atoms.

$$\mathbf{Q}_{dyn}=[Q_{dyn}^1,Q_{dyn}^2,...,Q_{dyn}^{n+m}]$ are the curvilinear coordinates associated with the internal deformation.
$n$ are the number of active coordinates and it can be smaller than $3Nat-6$ when reduced dimensionality is used, i.e. the quantum dynamics is performed only with $n$ coordinates. $m$ are the number of inactive coordinates ($n+m=3Nat-6$). In full dimensionality $m=0$. These $n$ active coordinates, $Q_{act}=[Q_{act}^1,Q_{act}^2,...,Q_{act}^{n}]$, will be call just $Q$ in the following.

There are several equivalent expressions for the KEO:

$\hat{T} = \frac{-\hbar^2}{2} \sum_{i,j} \frac{1}{\rho(Q)} \frac{d.}{d Q_i} \rho(Q)G^{i,j}(Q) \frac{d.}{d Q_j} + Vep(Q)$
