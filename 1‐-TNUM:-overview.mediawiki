== Introduction ==
TNUM is a Fortran 90 library which enables to calculate numerically and exactly kinetic energy operator (KEO), $\hat{\mathbf{T}}$, or the metric tensor (covariant, $\mathbf{g}$, or contravariant, $\mathbf{G}$, components) using several kinds of curvilinear coordinates for a molecular system of any size, without build in limitation. Furthermore, it provides subroutines to transform values of curvilinear coordinates to Cartesian ones. The reverse is also possible for most of the situations.

It can deal with reduced dimensionality KEO (rigid or flexible constraints or other approximations).
With respect to similar approaches or codes, it is highly flexible in terms coordinates. One can add several coordinates transformations (no limitation) between the coordinates used for the dynamics ($\mathbf{Q}_{dyn}$ or $\mathbf{Q}_{act}$) and the Cartesian coordinates (body-fixed).
The exactness is guaranteed by the automatic differentiation procedures used for all coordinate transformations (except one or two).


TANA is a Fortran 90 library which generates analytical KEO for polyspherical coordinates (with ou without sub-systems). With TNUM, It shares the same input file.

== Kinetic Energy Operator with curvilinear coordinates ==

The molecular system has $N_{at}$ atoms.

$\mathbf{Q}_{dyn}=[Q_{dyn}^1,Q_{dyn}^2,...,Q_{dyn}^{n+m}]$ are the curvilinear coordinates associated with the internal deformation.
$n$ are the number of active coordinates and it can be smaller than $3Nat-6$ when reduced dimensionality is used, i.e. the quantum dynamics is performed only with $n$ coordinates. $m$ are the number of inactive coordinates ($n+m=3N_{at}-6$). In full dimensionality $m=0$. These $n$ active coordinates, $\mathbf{Q}_{act}=[Q_{act}^1,Q_{act}^2,...,Q_{act}^{n}]$, will be call just $\mathbf{Q}$ in the following.

There are several equivalent expressions for the deformation part of KEO:

$\hat{\mathbf{T}}_{def} = \frac{-\hbar^2}{2} \sum{_{i,j}^{n,n}} \frac{1}{\rho(\mathbf{Q})} \frac{\partial}{\partial Q_i} \rho(\mathbf{Q})G^{i,j}(\mathbf{Q}) \frac{\partial}{\partial Q_j} + V_{ep}(\mathbf{Q})$

$\hat{\mathbf{T}}_{def} = \sum{_{i \geq j}^{n,n}} f_2^{i,j}(\mathbf{Q}) \frac{\partial^2}{\partial Q_i \partial Q_j} + \sum{^n_i} f_1^{i}(\mathbf{Q}) \frac{\partial}{\partial Q_i} +V_{ep}(\mathbf{Q})$

The presence of the extra-potential term, $V_{ep}(\mathbf{Q})$, is due to the use of a non-Euclidean volume element. For both expressions, the volume element (non-Euclidean) is:

$\tau_{def} = \rho(\mathbf{Q}) dQ_1 \cdot dQ_2 \cdots dQ_n$

With this volume element, the scalar product is defined as follows:

$\int \psi^{*}(\mathbf{Q}) \phi(\mathbf{Q}) \tau_{def}$

and a wave function, $\psi(\mathbf{Q})$, is normalized as follows: 

$\int \psi^{*}(\mathbf{Q}) \psi(\mathbf{Q}) \tau_{def}=1$

== Important remarks ==

For a given numerical value of the set of coordinates, $\mathbf{Q}$, TNUM only computes:
* The values of the metric tensor components, $G^{i,j}(\mathbf{Q})$ or $g_{i,j}(\mathbf{Q})$
* The values of the functions, $f_2^{i,j}(\mathbf{Q})$,  $f_1^{i}(\mathbf{Q})$ and $V_{ep}(\mathbf{Q})$
* The values of the Body-Fixed Cartesian coordinates, $x(\mathbf{Q})$ (or the reverse).

'''However, TNUM does not compute the KEO action on a quantum state.'''

== Installation ==

The installation is simple with a makefile. However, we do not have an fully automatic procedure (like configure ...). The program uses some Fortran 2003 features. Therefore, the compilers gfortran or ifort need to be recent.

For instance, the main executables can be built:

```bash
# Main Tnum/Tana executable:
make Tnum
# Example of Fortran drivers:
make Tnum_FDriver
# Example of c drivers:
make Tnum_cDriver
# Special Tnum/Tana executable for MCTDH:
make Tnum_MCTDH
# Special Tnum/Tana executable for MidasCpp:
make Tnum_MidasCpp
```

To build the TnumTana library:

```bash
make lib
```

Furthermore, one can add options:

```bash
make FC=ifort OMP=0 OPT=0 LAPACK=0 INT=4
  # FC=ifort to change the compiller to ifort
  # OMP=0/1 to turn off/on the OpenMP fortran flag.
  # OPT=0/1 to turn off/on the fortran optimization.
  # LAPACK=0/1 to turn off/on the lapack use
  # INT=4/8 to change the default integer
```

The library, '''libTnumTana_XXX_oppY_ompZ_lapackW_intV.a''' is created in the main directory.
Remarks : 

* XXX is the compiller (gfortran, ifort ...)
* Y is 0 or 1 (opt0 / opt1: compiler optimization)
* Z is 0 or 1 (omp0 / omp1: whitout/with OpenMP)
* W is 0 or 1 (lapack0 / lapack1: whitout/with lapack)
* V is 4 or 8 (int4 / int8)

If needed, the .mod files are in the '''obj/obj_XXX_oppY_ompZ_lapackW_intV''' directory.


With the following example:
```bash
make FC=ifort OMP=1 OPT=1 LAPACK=1 INT=4
```
Two libraries are generated:
* The first one, '''libTnumTana_ifort_opp1_omp1_lapack1_int4.a''', contains only Tnum-Tana subroutines. Therefore, other libraries are needed.
* The second one, '''libTnumTanaFull_ifort_opp1_omp1_lapack1_int4.a''', contains everything.


For the installation, on can use fpm ([https://fpm.fortran-lang.org Fortran Package Manager]). To build the library:

```bash
fpm build
```
 
To run some tests with fpm:


```bash
fpm run Tnum90 --< TESTS/exa_TnumDriver/dat_driver0 > res
```

== References ==
For TNUM, see:
# Lauvergnat, D., & Nauts, A. (2002). Exact numerical computation of a kinetic energy operator in curvilinear coordinates. Journal of Chemical Physics, 116(19), 8560. [https://doi.org/10.1063/1.1469019]
# Marsili, E., Agostini, F., Nauts, A., & Lauvergnat, D. (2022). Quantum dynamics with curvilinear coordinates: models and kinetic energy operator. Philosophical Transactions of the Royal Society A: Mathematical, Physical and Engineering Sciences, 380(2223). [https://doi.org/10.1098/rsta.2020.0388]

For TANA, see:
# Ndong, M., Joubert-Doriol, L., Meyer, H.-D., Nauts, A., Gatti, F., & Lauvergnat, D. (2012). Automatic computer procedure for generating exact and analytical kinetic energy operators based on the polyspherical approach. The Journal of Chemical Physics, 136(3), 034107. [https://doi.org/10.1063/1.3675163]
# Ndong, M., Nauts, A., Joubert-Doriol, L., Meyer, H., Gatti, F., & Lauvergnat, D. (2013). Automatic computer procedure for generating exact and analytical kinetic energy operators based on the polyspherical approach: General formulation and removal of singularities. The Journal of Chemical Physics, 139(20), 204107. [https://doi.org/10.1063/1.4828729]
